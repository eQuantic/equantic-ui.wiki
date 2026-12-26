# Photon Designsystem

> 🌐 Diese Seite auf: [English](DesignSystem) · [Português](DesignSystem-pt-BR) · [Español](DesignSystem-es) · [Français](DesignSystem-fr) · **Deutsch**

Das Designsystem hinter den [Write-once-Komponenten](WriteOnceComponents): eine vollständige Token- und Komponentenspezifikation (im Repository unter `docs/design/Photon-Design-System.dc.html` erhalten, die Quelle der Wahrheit), implementiert als **typisierte C#-Tokens** in `eQuantic.UI.Primitives` und von jedem Realisierungsziel konsumiert.

## Token-Schichten

- **Farben**: jede Farbe ist ein gepaartes helles/dunkles `ColorToken`; Komponenten halten niemals rohe Farben. Interaktive Varianten lösen fünf Untertokens auf (`Base`, `OnBase`, `Pressed`, ein echtes Token und keine Überlagerung, `Subtle`, `OnSubtle`). Deaktiviert ist keine Farbe: es ist eine Gruppe mit 38 % Deckkraft.
- **Datenfarben**: womit ein Diagramm Daten zeichnet, lebt ebenfalls am Theme, `IAppTheme.Data`, eine `DataPalette` aus acht festen Serienplätzen, eine sequenzielle Rampe, ein divergierendes Paar, die Statusstufen und ein Grau zur Abschwächung, geprüft von `PaletteAudit` (siehe [Styling](Styling)).
- **Typografische Skala**: rollengetrieben (`Display` … `BodyM`, `Caption`, `Label`) mit Dynamic-Type-Grenzen pro Rolle, dazu das **dichte Ende**, in dem jedes Desktop-Chrom lebt: `TitleSmall` (15/700, die Sprosse zwischen `Label` 13 und `Title` 20), `LabelSmall` (11, für Statusleisten, Inspektor-Anzeigen, Musterbeschriftungen) und `Overline` (10/800, gesperrt, die Zeile in Großbuchstaben über einer Gruppe). Eine Skala, die bei 12dp endet, ist eine Touch-Skala; eine Seitenleiste, eine Werkzeugleiste und eine Statusleiste leben alle darunter, und ohne diese Sprossen kommt jede von ihnen ein Fünftel zu groß heraus. Ein Stil trägt auch seinen **Schnitt**: `TypeStyle.Mono` wählt den nichtproportionalen (den des Systems selbst, SF Mono auf einem Mac), und `TypeStyle.Italic` den geneigten Schnitt (seit 0.2.0-preview.28 ist er eine ACHSE, also existieren fette Kursive und kursiver Code beide), was der Vermesser, der Rasterisierer und der Raster-Cache alle beachten, weil sie bereits auf den Stil schlüsseln.
- **Zeilenkästen folgen der Größe**: `TypeStyle.WithSize(size)` skaliert die Zeilenhöhe im selben Verhältnis (das einheitenlose `line-height` von CSS), und `TypeStyle.OfSize(size, weight)` leitet eine beim typografischen 1,25× ab. Nur die Größe zu flicken lässt eine größere Glyphe im alten Kasten, und so landet eine Unterlänge außerhalb ihrer Zeile.
- **Eine Größe kann dem Fenster folgen** (*seit 0.2.0-preview.61*): `TypeStyle.WithFluidSize(min, percentOfWindow, max)` ist das `clamp(34px, 4.2vw, 54px)` von CSS, eine Überschrift, die mit dem Fenster zwischen einem Boden und einer Decke wächst, statt bei jeder Fensterklasse zu springen. Das Web schreibt den Clamp und eine einheitenlose Zeilenhöhe, Photon löst die Größe aus dem Fenster auf, gegen das es layoutet (`TypeStyle.AtWindow`), und ein Ziel, das kein Fenster kennt (eine E-Mail), setzt die Decke, die `Size` hält. Eine mit `WithSize` angegebene Größe ist wieder eine Größe in dp. Sie ist für einen Absatz oder eine Rolle: ein `TextRun` nimmt aus seiner Überschreibung nur eine Größe, also wird ein fluider Lauf an seiner Decke gesetzt, und ein Lauf, der mit dem Fenster wachsen soll, wächst mit seinem Absatz.

  ```csharp
  var display = context.Theme.Type(TypeRole.Display).WithSize(40).WithFluidSize(34, 4.2f, 54);
  Text("Escolha o seu distrito.", styleOverride: display, headingLevel: 1);
  ```
- **Abstand** (`Space.S1`–`S16`, die Schritte der `Spacing`-Skala des Themes, 4dp-Basis, dem Gap gehörend, ein Margin existiert nicht), **Radius** (`Radius.Xs`–`Full`, von der Engine begrenzt), **Icon-Größen** (Photons vier, `IconSize`: 16/20/24/32), **Berührung** (Trefferzusage ≥48dp unter einem Finger, ein Boden von 24dp unter einem Zeiger), **Elevation** (ein analytischer Schatten pro Knoten), **Bewegung** (Dauern, Kurven und Feder).

## Dichte: derselbe Button, 32dp unter einem Daumen und 26dp unter einer Maus

`Density` (`Comfortable` | `Compact`) ist eine Eigenschaft des **Ziels**, niemals der Aufrufstelle: eine App bittet auf dem Mac nie um einen kleineren Button; der Mac bittet um eine dichtere App. Es ist die Dichte von Material und die Steuerelementgröße von Apple, und es ist das, was EINEN Baum auf einem Telefon und auf einem Desktop ehrlich hält.

`Sizing.Height`, `PaddingX`, `LabelSize` und `HitTarget` lösen sich danach auf (Small 32→26, Medium 40→32, Large 48→40, XLarge 56→48), und die Auswahlleiter ebenso (`SwitchWidth`/`SwitchHeight`/`SwitchThumb`/`SwitchTravel`, `SelectionBox`, `RadioDot`). Unter einem Zeiger **hört das Trefferziel auf zu wachsen**: das Minimum von 48dp ist die Zusage eines Fingers, und auf einer Werkzeugleiste aus 26dp-Buttons würden sich diese unsichtbaren Ränder gegenseitig überlappen. Es hält stattdessen einen Boden, `Touch.MinPointerTarget` (24dp), das Minimum, das SC 2.5.8 von WCAG 2.2 von einem Ziel verlangt: die Compact-Sprossen liegen darüber und wachsen gar nicht, und eine Checkbox oder ein Radio ohne Beschriftung, ein 20dp-Kasten, ist ein Ziel von 24 × 24. Im Web liegt das Spiel unter dem eigenen Inhalt des Steuerelements, also behält ein Button seinen Hover und ein Steuerelement innerhalb eines Pressable behält seine eigenen Treffer, auch wenn das Kind des Steuerelements keinen eigenen Kasten zeichnet (ein `InView`, ein `Adaptive`, ein helles und dunkles `Image`): die ersten Dinge darunter, die einen zeichnen, werden über das Spiel gehoben (*seit 0.2.0-preview.61*).

Sie erreicht Komponenten über `ComponentContext.Density`, dieselbe Tür, durch die das Theme kommt, also hat sich keine `Build`-Signatur geändert. Wer entscheidet, ist das Ziel: die macOS-Shell sagt `Compact`; der Web-Start liest `(pointer: fine)`.

### Der Server rendert in der Dichte des Browsers

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="DENSITY_COOKIE" src="src/eQuantic.UI.Runtime" -->

Der Server kann den Zeiger nicht sehen, also sagt es ihm der Browser: die Laufzeit hinterlässt die Dichte, um die ihr Zeiger bittet, in einem Sitzungscookie (`eq-density`), und jede spätere Anfrage der Sitzung wird damit gebaut, von ihrem ersten Byte an. Die Seite sagt, in welcher Dichte sie gebaut wurde, und die Hydration senkt in genau dieser, also übernimmt sie das ausgelieferte Markup so, wie es ist. Bei der ersten Anfrage einer Sitzung weiß der Server es noch nicht und baut `Comfortable`; unter einer Maus wechselt dann die ganze Seite auf einmal zu `Compact`, direkt nach der Hydration.

Das Cookie hält eine Darstellungstatsache über das Gerät und geht, wenn der Browser schließt; es gibt nichts zu konfigurieren.

> **Die Leiter lebt immer in der Token-Schicht.** Eine Komponente behält niemals eine private Kopie ihrer eigenen Größentabelle, denn eine Kopie kann der Dichte nicht folgen, um die das Ziel bittet. `Sizing.Avatar(size)` und die Auswahlsprossen existieren, damit ein Aufrufer dieselbe Zahl liest, die die Komponente zeichnet.

## Die Einstellungen der Person: Modus, Kontrast, weniger Bewegung und Textgröße

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Eine Person sagt ihrem System vier Dinge, die eine App beachten muss, und das Vokabular hält sie als einen einzigen Record, `SystemSettings`: `Mode` (hell oder dunkel), `Contrast` (ein `ContrastLevel`), `ReducedMotion` und `TypeScale` (die Textgröße der Person: der Faktor, um den der Fließtext der Plattform wächst, 1 im Standard, nie 0 oder weniger, und die Größe, die die Plattform selbst einem Text gibt). Jedes Mitglied ist `required`, daher kompiliert eine Shell oder ein Werkzeug nicht, die einen Host bauen und eines auslassen, und einen Standard-Record gibt es nicht. Die Namen sind die des Vokabulars, nie die einer Plattform: `ReducedMotion` ist Bewegung reduzieren auf Apples Systemen, „Animationen entfernen“ auf Android, die Animationseffekte unter Windows und `prefers-reduced-motion` in einem Browser.

Eine App schreibt dafür nichts. Ein Farb-Token löst sich mit Modus und Kontrast auf, wenn der Frame gemalt wird, jede Textrolle wächst so, wie ihr Stil es angibt ([Wie eine Rolle wächst](#wie-eine-rolle-mit-der-textgröße-der-person-wächst)), und die Übergänge und Schleifen des SDK selbst ruhen bei weniger Bewegung. Was jede Photon-Shell von ihrer Plattform liest, steht in [Photon](Photon-de#was-eine-photon-app-vom-system-übernimmt).

### Eine Komponente bittet um weniger Bewegung

Eine Komponente, die von selbst fortschreitet (eine Uhr, ein Karussell), liest `context.ReducedMotion`, wo sie die Dichte liest, und ruht, wenn es wahr ist:

```csharp
public override VisualNode Build(ComponentContext context)
{
    _resting = context.ReducedMotion;            // der Tick tut nichts, solange der letzte Build true las
    var step = _resting ? 0 : _step;             // und der Bildschirm zeichnet seinen Ruheschritt
    // ...
}
```

Es ist `false` auf dem Server, der die Einstellung der Person nicht kennen kann, die Antwort des Browsers im Web, sobald die Seite hydriert ist, und die des Systems auf Photon. Eine Seite hydriert mit der Bewegung, wie der Server sie geschrieben hat, und stellt sich dann in einem einzigen Render auf die Antwort des Browsers ein, wie bei der Dichte. Ändert sich die Antwort, wird jede Komponente, die sie gelesen hat, neu gebaut (eine stateful hört zuerst `OnDependenciesChanged`), und eine Komponente, die nichts gelesen hat, nicht. Eine Änderung des Kontrasts baut keine Komponente, und eine Änderung des Modus baut nur, was [den Modus zeigt](#eine-komponente-zeigt-den-modus): Eine Farbe ist ein Token, aufgelöst, wenn der Frame gemalt wird.

Das Web fragt den Browser nur einmal: Die Runtime hält eine einzige Abfrage und folgt ihrem Änderungsereignis, sodass jemand, der die Einstellung bei geöffneter Seite einschaltet, sie sofort ruhen sieht.

### Wie eine Rolle mit der Textgröße der Person wächst

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

Ein `TypeStyle` nennt in `Scaling`, wie er wächst, sodass eine Rolle, der Stil eines Komponenten-Slots und ein dort geschriebener Stil, wo er gebraucht wird, jeweils so wachsen, wie ihr Autor es gesagt hat. Es tritt an die Stelle der einzelnen Obergrenze, `TypeStyle.MaxScale`. Es gibt drei Arten und einen vierten Namen für den Fall, der nicht wächst:

| `TypeScaling` | Welche Größe bei der Textgröße der Person gilt |
|---|---|
| `Platform` | Die, die die Plattform selbst einem Text dieser Größe gibt, wobei Zeilenbox und Laufweite im Verhältnis des Stils bleiben. Das hat ein Stil, der nichts angibt. |
| `Linear(growth, ceiling)` | `size × min(ceiling, 1 + growth × (s − 1))`, wobei `s` der Faktor der Textgröße der Person ist, nie unter 0,5 gelesen. Die Zeilenbox wächst mit, die Laufweite bleibt. Ohne Obergrenze gibt es keine. |
| `Stops(…)` | Eine Größe und eine Zeilenbox bei jedem Faktor einer Tabelle, eine Gerade zwischen zweien und jenseits davon die Werte der Enden. Die Laufweite behält ihr Verhältnis. |
| `Fixed` | `Linear(0, 1)`: die eigene Größe des Stils bei jeder Textgröße. |

```csharp
// Grows a third as fast as the text size, and stops at 1.15 times its size.
var hero = new TypeStyle(34, 40, FontWeight.ExtraBold, -0.4f, TypeScaling.Linear(0.3f, 1.15f));
Text("R$ 1.240", styleOverride: hero);

// Set at 11dp at every text size.
var legal = new TypeStyle(11, 14, FontWeight.Regular, 0, TypeScaling.Fixed);
```

`PhotonTheme` nennt für jede Rolle ein Wachstum und eine Obergrenze: Display 0,3 und 1,15, Heading 0,5 und 1,4, Title und TitleSmall 0,8 und 1,6, BodyL, BodyM, Label, Caption und LabelSmall 1 und 2, Overline 0,6 und 1,4. `MaterialTheme` nennt für jede Rolle `Platform`, da Material seine Schrift in skalierten Pixeln angibt und jede Plattform sie auf ihre Weise wachsen lässt.

**Eine Tabelle von Stufen** ist die Art, wie Apple einen Stil angibt: eine Größe und ein Zeilenabstand bei jeder von zwölf Textgrößen, und der Zeilenabstand ist nicht das Verhältnis der Größe. Das ist Apples Body als Rolle:

```csharp
public sealed class AppleBodyTheme(IAppTheme inner) : IAppTheme
{
    private static readonly TypeStyle Body = new TypeStyle(17, 22, FontWeight.Regular, 0, TypeScaling.Platform).WithStops(
        new(14f / 17, 14, 19), new(15f / 17, 15, 20), new(16f / 17, 16, 21), new(1, 17, 22),
        new(19f / 17, 19, 24), new(21f / 17, 21, 26), new(23f / 17, 23, 29), new(28f / 17, 28, 34),
        new(33f / 17, 33, 40), new(40f / 17, 40, 48), new(47f / 17, 47, 56), new(53f / 17, 53, 62));

    public TypeStyle Type(TypeRole role) => role == TypeRole.BodyL ? Body : inner.Type(role);
    // …the rest delegates to inner
}
```

`WithStops` nimmt Größe und Zeilenbox des Stils aus der Stufe beim Faktor 1, und eine Tabelle ohne diese Stufe wird abgelehnt. Abgelehnt wird auch eine, deren Faktoren nicht streng steigen oder deren Größen oder Zeilenboxen kleiner werden. Mit `WithSize` ändert man die Größe eines solchen Stils: es skaliert die Tabelle mit der Größe, während `with { Size = … }` die Tabelle lässt, wie sie war. `WithFluidSize` lehnt einen Stil ab, der in Stufen wächst. Ein Wachstum ist höchstens 2, und `TypeStyle.OfSize` nimmt sein `scaling` ohne Standardwert, sodass jeder Aufruf sagt, wie sein Stil wächst. Eine Rolle, die Apples Body sein muss, gibt die Tabelle an: auf einem iPhone in der größten Bedienungshilfen-Größe setzt `Platform` einen Text von 17 auf 48, wo Apples Body 53 ist.

`ScaledSize`, `ScaledLineHeight` und `ScaledTracking` nehmen den `TypeScale` des Frames und sind die eine Auflösung, nach der jedes Ziel Schrift setzt. Sie rechnen in einfacher Genauigkeit und runden auf keine Stufe. Eine Größe, die dem Fenster folgt, wächst an ihren beiden Enden, jedes so, wie das Scaling des Stils eine Größe von so vielen dp wachsen lässt, und die Mitte folgt dem Fenster (`AtWindow(windowWidth, typeScale)`). Photons Textdienste zeichnen die Laufweite noch nicht (#2584).

### Die Seite folgt der Textgröße des Browsers

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeCss" src="src/eQuantic.UI.Web" -->

Das Web schreibt jede Größe, die ein Stil setzt, als Funktion einer einzigen Länge, `var(--eq-rem)`, die das Stylesheet des Themes als `1rem` deklariert: ein Produkt für `Platform`, ein `clamp()` für `Linear` und eine Summe von Rampen für `Stops`. Die Zeilenbox wächst mit, der Browser rechnet ohne Skript, und die App schreibt nichts.

- **Die eigene Schriftgröße des Browsers** bewegt jeden Text, in jedem Browser. Eigenes CSS der App, das die Größe der Wurzel ändert, etwa `html { font-size: 62.5% }`, nimmt jeden Text des SDK mit, lassen Sie die Größe der Wurzel also unverändert.
- **Die Textgröße des Systems** erreicht die Seite dort, wo der Browser sie anbietet. Das ausgelieferte Dokument trägt `<meta name="text-scale" content="scale">`, das Chrome ab 146 liest. Ein älteres Chrome auf Android ignoriert es.
- **Safari auf iOS** nimmt die Einheit aus dem Body-Stil des Systems: unter einer Regel, die nur auf iOS gilt, wird der Body in `font: -apple-system-body` gesetzt, und die Wurzel bleibt bei 16px. Auf einem iPhone ist ein Text ohne eigene Größe daher bei der Standard-Textgröße 17px groß, und `em` folgt ihm, während sich `rem` nicht bewegt.
- **Firefox und Safari auf dem Desktop** bieten keinen Weg, die Textgröße des Systems zu lesen, die Seite folgt also nur der Schriftgröße des Browsers.

Eine Komponente, die Geometrie aus einem Stil berechnet (die Zeile eines Codeblocks), liest die Textgröße im Browser, sobald die Seite hydriert ist: der Server hat die Seite bei 1 gebaut. Eine E-Mail schreibt jede Größe in `px`, da eine Nachricht keine Textgröße zu lesen hat. Ein Layout, das bei großer Textgröße nicht passt, läuft über, bis Zeilen gestapelt werden können (#2479).

### Eine Komponente zeigt den Modus

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode AppMode" src="src/eQuantic.UI.Primitives" -->

Ein Umschalter für hell und dunkel zeigt, in welchem der beiden die App ist. Er liest `context.AppMode` und bittet `IThemeController` um einen anderen:

```csharp
public sealed class ThemeSwitch(IThemeController? theme = null) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        SegmentedControl(["Light", "Dark"], context.AppMode == ThemeMode.Dark ? 1 : 0,
            picked => theme?.Apply(picked == 1 ? ThemeMode.Dark : ThemeMode.Light));
}
```

`AppMode` ist die eigene Wahl der App, solange sie eine hat, und sonst die des Systems. Ändert er sich, wer auch immer ihn geändert hat (dieser Umschalter, ein anderer Teil der App, das System der Person), werden die Komponenten, die ihn gelesen haben, neu gebaut und sonst nichts. Der Umschalter hält kein eigenes Feld und abonniert nichts.

`theme.Apply(null)` beendet die Wahl der App und folgt wieder dem System, und genau das verlangt ein drittes Segment, „System“. Ein Modus, den die App angewendet hat, gilt, bis die App einen anderen anwendet, auf jedem Ziel: Wechselt das System von Tag auf Nacht, nimmt es ihn nicht zurück.

Der Server zeichnet eine Seite, die dem System folgt, mit `AppMode` hell, da er das System der Person nicht sehen kann. Die Seite hydriert, wie sie ausgeliefert wurde, und stellt sich in einem einzigen Render auf die Antwort des Browsers ein.

**Wähle niemals eine Farbe danach.** Ein `ColorToken` hält beide Modi, und jedes Ziel löst ihn dort auf, wo es malt. Im Web malt eine Änderung des Modus die Seite ohne jeden Build neu, also wäre eine in einem Build gewählte Farbe die des anderen Modus, bis etwas die Komponente neu baut. Keine Komponente, die das SDK ausliefert, liest `AppMode`.

## Spezifikationstreue wird geprüft, nicht angestrebt

- Tokenwerte sind festgenagelt, und **der Kontrast wird in Tests neu berechnet** für jedes
  behauptete Paar, zweimal: das WCAG-2-Verhältnis und der APCA-Helligkeitskontrast (Lc 75 für
  Lauftext, 60 für gedämpften Text, Links und Beschriftungen, 15 für die Grenze eines Feldes), in
  beiden Themes. APCA ist der Grund, warum die Füllungen der dunklen Palette heller sind, mit
  dunklem Text darauf.
- Die eigenen Seiten des Designsystems werden am SDK gehalten: eine Zahl, die eine Seite ausgibt,
  wird mit ihrem Token verglichen, der Status eines Blocks wird aus der öffentlichen API abgeleitet,
  und jedes öffentliche Token wird in `docs/design/tokens.json` veröffentlicht oder als ausgenommen
  benannt.
- Komponentenmetriken kommen aus den Tabellen der Spezifikation (z. B. die Größentabelle von Button: Höhen 32/40/48/56) und werden auf allen Achsen geprüft: Festlegungen des C#-Web-Realisierers, native Golden-Bilder (hell und dunkel), Ausführung transpilierter Fixtures in vitest.
- Die Regeln des Stilauflösers leben in zielneutralem C#: die Farben jeder Variante, einschließlich der abgeleiteten Outline/Ghost/Link, kommen aus `IAppTheme.Colors(variant)`, und der Write-once-`Button` leitet daraus seine Füllungen für gedrückt und Hover ab (eine gefüllte Variante tauscht Base gegen Pressed auf derselben Form, Outline und Ghost nehmen `SurfaceSubtle`).

## Die Regel „generiert, niemals handgeschrieben“

Client-Artefakte, die **Werte** des Designsystems tragen, werden aus der einzigen C#-Quelle generiert und in CI byteweise festgenagelt (eine Abweichung bricht den Build; Umgebungsvariablen-Flüsse regenerieren):

| Artefakt | Generator | Regenerieren mit |
|---|---|---|
| Normatives Stylesheet (benutzerdefinierte Eigenschaften, `.eq-type-*`, `.eq-elevation-*`, Bewegungsvariablen) | `PhotonCssGenerator` | (reine Funktion, pro Wert getestet) |
| `design-system.generated.ts` (Tokens, Theme-Objekt, Größentabelle von Button) | `DesignSystemTsGenerator` | `EQ_UPDATE_DESIGN_TS=1` |
| `icons.generated.ts` (Pfaddaten der Glyphen) | `IconTsGenerator` | `EQ_UPDATE_ICONS_TS=1` |
| Eingebettete transpilierte Komponentenmodule | lebende eqc-Ausgabe | `EQ_UPDATE_TRANSPILED=1` |

Dieselbe Regel treibt die Hydration: SSR (C#-Realisierer) und Client-Lowering (TS) werden durch gegenseitig festgenagelte Literale in beiden Testsuiten byteidentisch gehalten.

## Icon-Pipeline

Ein kuratiertes `Icons`-Enum (23 Glyphen und wachsend: `Menu`, der Navigationsauslöser der kompakten Shell, kam in 0.2.0-preview.26) mit den Pfaddaten, die **einmal** im C#-`IconRegistry` leben (24×24-Alphamasken mit einem Pfad): das Web gibt inline `<svg fill="currentColor">` aus (die Tönung fährt genau wie Text auf dem Farbtoken mit), die TS-Seite konsumiert das generierte Modul, und der künftige native Glyphen-Atlas rasterisiert aus demselben Register. Kontur und Füllung sind verschiedene Glyphen; Icons ignorieren Dynamic Type.

## Styling ohne CSS: die atomare Engine

Geschrieben wird zu 100 % in typisiertem C# (`BoxStyle`, `StyleDiff`, Tokens), und es gibt keine CSS-Ebene. Drei Gesetze regieren die Web-Realisierung:

1. **Eine Semantik**: dasselbe Stilvokabular treibt dp-Werte auf Photon und CSS im Web.
2. **Keine Ausdrucksdecke**: Wrap, Grid, AspectRatio, AlignSelf, Gruppen-Opacity, statisches Transform2D, Hover/Focus-Zustandsdiffs, Anpassung nach Fenstergrößenklasse (`AdaptiveNode`), Pinned, Layer, Scrollen auf beiden Achsen.
3. **Kein Umschreiben durch Konstruktion**: jede reguläre Deklaration senkt sich auf EINE dedupliziert atomare Klasse (`eq-` + FNV-1a-Hash von `prop:value`, nach einem Unterstrich, wenn der Hash mit `vc`, `vm` oder `vx` beginnt, die die Zweige eines `AdaptiveNode` benennen); Theme-Farben verweisen auf `var(--eq-color-*)`; SSR sammelt die Regeln der Seite in ein einziges `<style id="eq-atomic">`, das der Client **nach Identität übernimmt** (Hydration = Klassengleichheit, durchgehend vom e2e-Identitätstest erzwungen). ~118 Regeln / 4,8 KB deckten den gesamten Showroom ab. Was jeder Knoten einer Art gleich deklariert, ist stattdessen eine Klasse der Art, einmal im Stylesheet des Themes geschrieben: `eq-box` an jeder Box, Row und Column (border-box, und ein Ziel des Zeigers), `eq-press` an jedem Pressable (der Button des Browsers zurückgesetzt), sodass das Markup einer Seite sie nicht an jedem Element wiederholt.

Pseudozustände senken sich auf atomare Pseudovarianten-Regeln (`:hover`/`:focus-visible`, null JS); Größenklassen auf feste Medien-Gate-Klassen. Der C#-`StyleAtomizer` und der TS-`style-atomizer.ts` sind byteidentische Zwillinge (gegenseitig festgenagelte Fixture).

## Theming = ein `IAppTheme` bereitstellen

Eine Schnittstelle (Farben als helle/dunkle `ColorToken`-Paare, Typrollen, Formskala, Elevationsspezifikationen, Deckkraft für deaktiviert, und das Dokument um die Komponenten herum: siehe [Das Dokument gehört dem Theme](#das-dokument-gehört-dem-theme)), ausgewählt über `AddUI(...).UseTheme(...)` und von SSR zum Client überbrückt.

**Hell/dunkel zur Laufzeit umzuschalten ist ein DIENST**: `IThemeController` wird wie jede Fähigkeit über einen Konstruktor genommen, und die Komponente erfährt niemals, welches Ziel geantwortet hat. Der native Runner übermalt das Fenster gegen die andere Palette, der Browser kippt eine einzige `color-scheme`-Deklaration (die ganze Web-Palette ist als `light-dark()`-Paare geschrieben, der Tausch baut also nur, was [den Modus zeigt](#eine-komponente-zeigt-den-modus)). `ITextClipboard` wird auf dieselbe Weise für den eigenen Kopieren-Button einer Seite angeboten. Zwei Implementierungen werden ausgeliefert: **PhotonTheme** (die Vorgabe) und **MaterialTheme** (echtes Material 3: Grundlinie `MaterialTheme.Instance` oder dynamische Farbe `FromSeed(color)` über eine CAM16/HCT-Portierung, die gegen Googles Werte validiert ist). Die Form wird vom Theme getrieben; derselbe Komponentenbaum trägt mit einer Zeile eine andere Marke.

### Kontraststufen

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="enum ContrastLevel" src="src/eQuantic.UI.Primitives" -->

Wer den Kontrast seines Systems erhöht, bekommt eine Palette eine Stufe kräftiger, und die App
schreibt nichts dafür. Die Einstellung des Systems ist die Eingabe, wie bei Hell und Dunkel: Kontrast
erhöhen auf iOS und macOS, die Kontraststufe ab Android 14 und `prefers-contrast: more` im Browser.
Die Kontrastdesigns von Windows ersetzen die ganze Palette durch die des Systems und sind eine eigene
Anfrage.

Jedes `ColorToken` wird auf zwei Achsen aufgelöst, `token.Resolve(ThemeMode, ContrastLevel)`, und ein
Theme sagt mit `WithMore`, was aus einem Token bei `ContrastLevel.More` wird:

```csharp
public ColorToken TextMuted { get; } =
    new ColorToken(light, dark).WithMore(moreLight, moreDark);
```

Ein Token ohne More-Paar wird zu seinem Standard-Paar aufgelöst, sodass ein Theme, das nie von
Kontraststufen gehört hat, auf beiden gleich malt. PhotonTheme liefert die More-Palette des Handoffs:
eine APCA-Stufe höher (Muted-Text 60 → 75, Secondary 75 → 90, Beschriftungen auf Füllungen und
Subtles 60 → 75, BorderStrong 15 → 30), nie unter den WCAG-2-Zielen, und seine Tests laufen einmal je
Stufe. Im Web werden die Farbvariablen des Themes unter `@media (prefers-contrast: more)` neu
deklariert, sodass jede atomare Klasse ohne eigene Klasse folgt. Photon löst jedes Token beim Malen
mit der Stufe auf.

Ein eigenes Token der App steigt genauso, ob sein Theme ein More-Paar angibt oder nicht. Das
Web schreibt ein Token mit More-Paar mit beiden Paaren, jedes hinter einem Schalter, den dieselbe
Abfrage umlegt, sodass ein Text, ein Rahmen oder eine Kachel in seiner Farbe ihre More-Farben im Web
wie auf Photon malt.

#### Eine mittlere Stufe

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="WithMedium" src="src/eQuantic.UI.Primitives" -->

`ContrastLevel` hat drei Mitglieder: `Standard`, `Medium` und `More`. Eine Sprache, die eine mittlere
Stufe definiert, Materials mittleren Kontrast, gibt dafür mit `WithMedium` ein Paar an, neben
`WithMore`:

```csharp
public ColorToken Outline { get; } =
    new ColorToken(light, dark)
        .WithMedium(mediumLight, mediumDark)
        .WithMore(moreLight, moreDark);
```

Jeder Aufruf gibt eine Stufe an und lässt die andere, wie sie war, sodass die beiden Aufrufe in jeder
Reihenfolge dasselbe Token ergeben. Ein Token behält die Paare, wie sie angegeben wurden, auch ein
Bein, das seinem Standard-Bein gleicht: „bei Medium wie bei Standard, bei More kräftiger“ ist ein
Token, das ein Theme angeben kann.

Eine Stufe, die ein Token nicht angibt, beantwortet die nächste, die es angibt:

| Gelesene Stufe | Das Token antwortet |
|---|---|
| `Medium` | sein Medium-Paar, sonst sein More-Paar, sonst sein Standard-Paar |
| `More` | sein More-Paar, sonst sein Medium-Paar, sonst sein Standard-Paar |

So malt ein Theme, das nur More angibt, es bei Medium, und ein Token, das nur Medium angibt, behält es
bei More: Wer den meisten Kontrast verlangt, bekommt nie weniger als auf der Stufe darunter. Zwei
Tokens sind gleich, wenn sie gleich malen, ein Medium-Paar, das dem More-Paar gleich angegeben wird,
ändert also nichts, und `WithOpacity`, `MidpointWith` und die Referenztöne leiten alle drei Stufen
ab. Die Zahlen von `ContrastLevel` sind die Reihenfolge, in der die Stufen hinzukamen (`Medium` ist 2),
nie eine Kontrastordnung: Vergleichen Sie Stufen nicht mit `<` oder `>`.

Welche Einstellung welche Stufe wählt:

| Ziel | `Standard` | `Medium` | `More` |
|---|---|---|---|
| Android ab 14 | die Kontraststufe unter 1/3 | ab 1/3 | ab 2/3 |
| iOS und macOS | Kontrast erhöhen aus | nie: Apple definiert zwei Stufen | Kontrast erhöhen an |
| Windows | kein Kontrastdesign | nie | ein Kontrastdesign |
| Das Web | `prefers-contrast` ist nicht `more` | nie: kein Browser meldet eine mittlere Stufe | `prefers-contrast: more` |

Androids Zahl reicht von -1 bis 1, und seine Einstellungen schreiben 0, 0,5 und 1, die die drei Stufen
wählen. Android vor 14 ist `Standard`. Die Schwellen sind die, mit denen Material Components für
Android unter den drei Paletten eines Themes wählt. Eine Seite in einem Browser auf einem Telefon, das
auf die mittlere Stufe eingestellt ist, malt `Standard`, wo eine Photon-App auf demselben Telefon
`Medium` malt, weil keine API der Seite die Zahl gibt. PhotonTheme gibt kein Medium-Paar an: Seine
Sprache definiert zwei Stufen, also ist sein Medium sein More. `MaterialTheme` gibt noch keines über
Standard an.

### Theme-Slots

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ControlsTheme" src="src/eQuantic.UI.Primitives" -->

Was ein Control aussehen lässt wie es selbst, sagt das Theme, über Slots: ein Record je
Komponentenfamilie, jedes Mitglied optional. `Controls` ist die Leiter, die jedes Control mit Größe
liest (Höhe, horizontales Padding und Beschriftungsgröße je Größe und Dichte, dazu Abstand, Icon und
Radius je Größe), und `Button` hält die eigene Leiter des Buttons und die Werte, die er statt Konstanten
liest (seine Mindestbreite, Gewicht und Laufweite der Beschriftung, Breite und Farbe der Kontur, das
Padding eines Links und die
Füllung der Varianten Outline und Ghost unter dem Zeiger oder beim Drücken).

Ein Control nimmt jeden Wert aus dem Slot seiner Familie, dann aus dem `Controls` des Themes, dann
aus seinem eigenen Standard, bei der Dichte des Ziels. Ein Theme, das die Höhe eines mittleren
Controls ändert, ändert also alle mittleren Controls zugleich:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(
    controls: new ControlsTheme
    {
        Height = new DensityLadder
        {
            Comfortable = new SizeLadder { Medium = 44 },
            Compact = new SizeLadder { Medium = 36 },
        },
    })));
```

Eine ausgelassene Sprosse behält die des Designsystems: `With` legt jeden Slot, den es bekommt, Mitglied
für Mitglied über den des Themes, sodass ein genannter Wert alle anderen behält, die das Designsystem
gesetzt hat, verschachtelte Leitern eingeschlossen. Es reicht jedes andere Mitglied des Themes weiter, die Standards eingeschlossen, während ein von Hand
umhülltes Theme nur die Mitglieder weiterreicht, die es deklariert. Die Slots erreichen den Browser
mit dem Rest des Themes, sodass eine Seite sie nach der Hydratation behält. PhotonTheme füllt sie mit
den Größen des Designsystems selbst, und der Button von MaterialTheme ist der Standardbutton von
Material 3.

#### Der eigene Stil einer Komponente

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="ButtonTheme? style = null" src="src/eQuantic.UI.Components" -->

Eine Komponente nimmt auch den Slot-Record ihrer Familie als `style:`, Member für Member über den Slot des
Themes gelegt: Was sie benennt, gewinnt, und was sie null lässt, kommt aus dem Slot, dann aus der Leiter und
dem Standard. Es ist der erste Schritt der Reihenfolge, für eine Instanz, wo `With` für ein ganzes Theme gilt:

```csharp
Button("Delete", Variant.Outline, style: new ButtonTheme { MinWidth = 120 })
Checkbox(accepted, onChanged, "I agree", style: new SelectionControlsTheme { Box = new DensityPair { Comfortable = 24 } })
Dialog("Delete the report?", "It goes for good.", actions, style: new ModalTheme { DialogMaxWidth = 480 })
```

Die Buttons (`Button` und `FormSubmit` mit `ButtonTheme`, `IconButton` mit `IconButtonTheme`), die Chips
(`ChipTheme`), die Auswahl-Controls (`Checkbox`, `RadioGroup`, `Switch` und `Slider` mit
`SelectionControlsTheme`) und der Fortschritt (`ProgressBar`, `PullToRefresh` und `Skeleton` mit
`ProgressTheme`) nehmen ihn, im Web und auf Photon gleichermaßen.

Ebenso die Badges (`Avatar`, `Badge` und `EmptyState` mit `BadgeTheme`), die Hinweise (`Banner`, `Toast` und
`CookieConsent` mit `NoticeTheme`), die Flächen (`Dialog`, `BottomSheet` und `Drawer` mit `ModalTheme`) und die
Menüs (`Menu`, `ContextMenu`, `Popover` und `Tooltip` mit `MenuTheme`). Ein Avatar, den sein eigener Stil
bemisst, verschiebt die Trennlinie der Listenzeile, die er anführt.

#### Die Slots der Formularelemente

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record IconButtonTheme" src="src/eQuantic.UI.Primitives" -->

Die Formularelemente haben einen Slot pro Familie, gelesen in derselben Reihenfolge:

| Slot | Gestaltet |
|---|---|
| `IconButton` | IconButton: die Glyphenstufen, die Form, die Kontur, und Füllung und Tönung der ruhigen Arten |
| `Input` | TextInput, SearchField, Select, TimePicker: Abstände, der Rahmen in Ruhe und im Fokus, die Ecken, die Füllungen, die Schrift von Beschriftung und Hilfe, und das Panel einer Auswahl und seine Zeilen |
| `SelectionControls` | Checkbox, RadioGroup, Switch, Slider: das Kästchen, der Punkt, Schiene und Knopf des Switch, Schiene und Griff des Slider |
| `Segmented` | SegmentedControl, Stepper: der innere Rand, die Schiene und ihr Umriss, das gewählte Segment, Rahmen und Glyphen des Stepper |
| `Chip` | Chip: Abstand, Beschriftung, Ecke, Füllung, der Umriss eines nicht gewählten Filter-Chips und der Rahmen, wenn er gewählt ist |

Ein Auswahlelement ändert sich nur mit der Dichte, darum sind seine Größen ein `DensityPair` mit einer
komfortablen und einer kompakten Seite. Auch die Größe einer Glyphe steht im Slot, in dp.
Eine Farbe, die das Element von seiner Variante nimmt, bleibt die der Variante; der Slot hält
die, die das Element selbst gewählt hat.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(
    selectionControls: new SelectionControlsTheme
    {
        Box = new DensityPair { Comfortable = 24, Compact = 20 },
    }));
```

MaterialTheme füllt die fünf aus den Komponentenspezifikationen von Material 3: ein Textfeld mit 56dp,
eine Checkbox mit 18dp, ein Switch mit 52 mal 32 und ein Chip mit 32dp und kleiner Ecke.

#### Die Slots der Oberflächen

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ModalTheme" src="src/eQuantic.UI.Primitives" -->

Die Oberflächen, Menüs, Hinweise, der Fortschritt und die Karten haben eigene Slots: `Modal` (der
Dialog, das BottomSheet und der Drawer), `Menu` (das Popover, das Menu und der Tooltip), `Notice` (der
Toast, das Banner und die Cookie-Einwilligungskarte), `Progress` (die ProgressBar, PullToRefresh und
das Skeleton) und `Card`. Jeder hält, was seine Komponenten statt Konstanten lesen, die maximale
Breite und die Abstände eines Dialogs, Erhebungen, Formen und Farben, während das Verhalten (die Schwelle
eines Ziehens, eine Dauer) bei der Komponente bleibt. PhotonTheme füllt sie mit den eigenen Größen des
Design Systems, und MaterialTheme mit den Komponentenspezifikationen von Material 3.

Eine Farbe, die schon eine der Rollen des Themes gibt, etwa die Schrift eines Tooltips oder eines Toasts, bleibt in
beiden Themes null, sodass ein Theme, das die Rolle umfärbt, auch die Komponente umfärbt.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(modal: new ModalTheme { DialogMaxWidth = 560 }));
```

#### Die Slots der Navigation und der Sammlungen

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record NavigationTheme" src="src/eQuantic.UI.Primitives" -->

Navigation und Sammlungen lesen ihre auf dieselbe Weise. `Navigation` hält das Aussehen der Tabs, der
Navigationsleiste und -schiene, der App-Leiste, der Brotkrumen, der Seitennavigation und der
Seitenanzeige, `List` das des Listeneintrags, des Trenners, des Akkordeons und der Wischzeile, `Table`
das der beiden Tabellen, `Badge` das des Badges, des Avatars und des leeren Zustands, und `Calendar`
das des Kalenders und der Datumsauswahl: ihre Größen, Abstände, Ränder und den Typ der Beschriftung,
und die Farben, die jedes selbst wählt. Eine Farbe, die eine Variante gibt, bleibt die der Variante.
PhotonTheme lässt eine Farbe, die eine seiner Rollen ist, leer, auch die Kontur und die ruhige Füllung
des Button: die Komponente liest die Rolle selbst, sodass ein Theme, das die Rolle umfärbt, auch sie
umfärbt. Auch der Stil des gerenderten Dokuments ist ein Slot, `Markdown` (siehe
[Markdown](Markdown-de)), ebenso das Aussehen eines Elements, das eine sortierbare Liste trägt, `Sortable` (siehe
[Components](Components-de)). MaterialTheme füllt Navigation, List, Badge und Calendar aus den
Spezifikationen von Material 3: eine 80dp hohe Navigationsleiste mit Indikatoren von 64 mal 32, eine
64dp hohe App-Leiste, 56dp hohe Listeneinträge, ein 6dp kleines Badge und 40dp große Tage.

### Das ganze Aussehen eines Teils und die Rezepte eines Buttons

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record PartStyle" src="src/eQuantic.UI.Primitives" -->

Ein `PartStyle` legt das ganze Aussehen eines Teils einer Komponente in einem Wert fest. Jedes Member ist optional.

| Member | Was es festlegt |
|---|---|
| `Padding`, `Background`, `Foreground`, `Border`, `CornerRadius`, `Elevation`, `Shadows`, `Opacity`, `Transition` | die Box des Teils, wie `BoxStyle`, jede Farbe ein `ThemeColor`, die Füllung ein `ThemeBrush` und der Rand ein `ThemeBorder` |
| `Shape` | eine Stufe der Formenskala des Themes; `CornerRadius` gewinnt |
| `Role`, `Type`, `IconSize` | Schrift und Icon-Größe dessen, was der Teil enthält |
| `Hover`, `Focus`, `Pressed`, `Disabled` | ein `PartDiff`: was dieser Zustand an Füllung, Tinte, Umriss, Erhebung, Schatten und Deckkraft ändert |

`PartStyle.Merge(under, over)` legt ein Aussehen Member für Member über ein anderes, auch jeden Diff. Ein Aussehen,
das eine `Role` und keinen `Type` nennt, verwirft den `Type` darunter, und eines, das ein `Shape` und keinen
`CornerRadius` nennt, die Ecken darunter. `ApplyTo(box, theme, variant, disabled)` legt
ein Aussehen über einen `BoxStyle`: Was das Aussehen festlegt, gewinnt, und was es null lässt, bleibt das der Box.
Eine eigene Komponente zeichnet einen Teil genauso:

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Border = new ThemeBorder(1, ColorRole.Border),
    Shape = ShapeScale.Medium,
    Hover = new PartDiff { Border = new ThemeBorder(1, ColorRole.BorderStrong) },
};

return Box(card.ApplyTo(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, context.Theme), Text("Total"));
```

#### Eine Farbe, die eine Rolle nennt

Ein `ThemeColor` ist eine eigene Farbe (ein `ColorToken`), eine Rolle des Themes (`ColorRole`) oder keine Farbe:

```csharp
ThemeColor fill = ColorRole.Base;                                    // the fill of the variant being drawn
ThemeColor outline = ColorRole.BorderStrong;                         // a role of the theme
ThemeColor primary = ThemeColor.Of(ColorRole.Base, Variant.Primary); // a role of a variant it names
ThemeColor tint = ColorRole.TextPrimary.WithOpacity(0.1f);           // a role at an opacity
ThemeColor hovered = ColorRole.OnBase.WithOpacity(0.08f).Over(ColorRole.Base); // a layer over a fill
ThemeColor brand = new ColorToken(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB)); // a literal
ThemeColor none = ThemeColor.None;                                   // no colour
```

`ColorRole` hat ein Member für jede Farbe von `IAppTheme` und für jedes Member der Farben einer Variante (`Base`,
`OnBase`, `Pressed`, `Subtle`, `OnSubtle`, `Hover`), unter demselben Namen. Die Farbe wird aus dem Theme gelesen, das
dort gilt, wo die Komponente gebaut wird. Ein Theme, das eine Rolle umfärbt, färbt also jedes Aussehen um, das sie
nennt, auch ein `Theme` um einen Teil eines Bildschirms. `ThemeColor.None` nimmt weg, was ein darunterliegendes
Aussehen in Ruhe oder deaktiviert festlegt, und eine Seite eines `Border`, deren Farbe `ThemeColor.None` ist, ist keine Seite. Im Diff eines `Hover`, `Focus` oder
`Pressed` lässt `None` das Aussehen in Ruhe stehen, außer in einem `Border`: Der Rand des Diffs ersetzt den ganzen Rand,
ein Rand ohne Farbe nimmt den Umriss in diesem Zustand also weg.

#### Eine Füllung, die ein Brush ist

Das `Background` eines Aussehens, im Ruhezustand und in einem `PartDiff`, ist ein `ThemeBrush`: ein
[Brush](Styling-de#die-füllung-einer-box-ist-ein-brush), dessen Farben `ThemeColor`s sind. Ein `ThemeColor`, eine `ColorRole` und ein `ColorToken`
werden zu einer Füllung in einer Farbe konvertiert, und ein `Brush` zu einem Verlauf oder einer Grafik in den Tokens
des Themes. `ThemeBrush.Of(shape, colors…)` ist ein Brush, dessen Farben aus dem Theme gelesen werden: ein
`ThemeColor` für jede Farbe, mit der die Form malt, in der Reihenfolge von `Brush.Colors`, und eine andere Anzahl
wird abgelehnt. `ThemeBrush.None` legt keine Füllung fest.

```csharp
var sheen = Brush.Linear(GradientDirection.ToRight, theme.Surface, theme.Surface);   // only its shape is used

var card = new PartStyle
{
    Background = ThemeBrush.Of(sheen, ColorRole.Surface, ColorRole.SurfaceSubtle),   // a gradient of two roles
};
```

Die Farben werden dort aufgelöst, wo die Komponente gebaut wird, sodass der Verlauf einem Theme folgt, das eine
Rolle umfärbt. Eine Füllung, die ein Aussehen festlegt, ersetzt die ganze Füllung der Box, samt Schichten.

#### Ein Schatten, der eine Rolle nennt

Die `Shadows` eines Looks, im Ruhezustand und in einem `PartDiff`, sind `ThemeShadow`s: ein Schatten, dessen Farbe ein `ThemeColor` ist, ein Rezept nennt also eine Rolle, und ein Theme, das die Rolle umfärbt, färbt den Schatten um. Ein `ShadowSpec` wird zu einem. Ein Look, der eine Liste angibt, ersetzt die Liste darunter, und ein Schatten, dessen Farbe zu keiner aufgelöst wird, fällt weg.

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Shadows = [new ThemeShadow(0, 0, 0, 1, ColorRole.BorderStrong) { Inner = true }],   // ein Ring von 1dp innen, in einer Rolle
};
```

#### Die Arten eines Buttons sind Rezepte

`ButtonTheme` enthält `Controls`, `MinWidth` und `Container`. `Container` ist ein `VariantStyles`: ein `PartStyle` je
`Variant` und `All`, das unter jedes gelegt wird. Ein `Button` zeichnet das Rezept seiner Variante und entscheidet
selbst nichts nach der Variante. `ButtonTheme.Default` legt die zehn Arten des SDK in Rollen fest, und `PhotonTheme`
antwortet damit:

| Variante | In Ruhe | Hover und Druck |
|---|---|---|
| `Primary`, `Secondary`, `Destructive`, `Success`, `Warning`, `Info`, `Tertiary` | mit `Base` gefüllt, Tinte `OnBase` | `Hover`, `Pressed` |
| `Outline` | ohne Füllung, 1dp Umriss in `BorderStrong` | `SurfaceSubtle` |
| `Ghost` | ohne Füllung | `SurfaceSubtle` |
| `Link` | ohne Füllung, 6dp Padding auf jeder Seite | keiner |

Der Slot eines Themes und das `style:` eines Buttons liegen Member für Member über `ButtonTheme.Default`. Ein Theme,
das den Slot `Button` nicht beantwortet, zeichnet diese Rezepte mit seinen eigenen Farben. Die Leiter der Controls
gibt Höhe, Padding, Abstand, Icon-Größe und Radius vor, und ein Rezept, das ein Padding, eine Icon-Größe oder eine Form festlegt, gewinnt gegen die Leiter. Die
Beschriftung wird im `Type` des Rezepts in der Größe der Leiter gesetzt. Ein Rezept, das eine `Role` und keinen `Type` festlegt, nimmt Schriftstärke und Laufweite von der Rolle und die Größe von der Leiter.

Eine nähere Schicht gewinnt gegen eine fernere, ihr `All` eingeschlossen. Die Reihenfolge ist das `style:` des Buttons
(das Member der Variante, dann sein `All`), dann der Slot des Themes (das Member der Variante, dann `All`), dann
`ButtonTheme.Default` (das Member der Variante, dann `All`). So färbt `style: new ButtonTheme { Container = new() { All = new() { Background = brand } } }`
einen gefüllten Button um, und ein mit `With(button: …)` über `MaterialTheme` gelegtes Theme, das `All` festlegt,
gewinnt gegen die Rezepte von Material. Innerhalb einer Tabelle gewinnt das eigene Member der Variante gegen das `All`
dieser Tabelle:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(button: new ButtonTheme
{
    Container = new()
    {
        All = new() { Type = TypeStyle.OfSize(13, FontWeight.Bold, 0.1f, TypeScaling.Linear(1, 1.3f)) },
        Outline = new() { Border = new ThemeBorder(2, ColorRole.BorderStrong) },
        Ghost = new() { Background = ColorRole.SurfaceSubtle },
    },
})));
```

Ein Rezept, das `Disabled` festlegt, zeichnet diesen Diff, solange der Button deaktiviert ist oder lädt. Ein Rezept,
das keinen festlegt, zeichnet Füllung, Tinte und Umriss mit dem `DisabledOpacity` des Themes. Ein deaktivierter Button
hat weder Hover-, Fokus- noch Druck-Aussehen.

#### Eine eigene Art

`VariantStyles.Every(look)` setzt ein Aussehen in jede Variante. Ein Button, der es als `style:` erhält, zeichnet
also diese Art, welche Variante er auch nennt. Ein Member, das das Aussehen null lässt, behält, was die Art darunter
festlegt. Eine ganze Art legt daher jedes Member fest, das sie nicht erben darf:

```csharp
var tinted = new ButtonTheme
{
    Container = VariantStyles.Every(new PartStyle
    {
        Background = ColorRole.Subtle,
        Foreground = ColorRole.OnSubtle,
        Padding = EdgeInsets.Symmetric(Space.S4, 0),
        Border = new ThemeBorder(0, ThemeColor.None),
        Hover = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.08f).Over(ColorRole.Subtle) },
        Pressed = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.1f).Over(ColorRole.Subtle) },
    }),
};

return Button("Save", style: tinted);
```

#### Die Buttons von Material

`MaterialTheme` (Paket `eQuantic.UI.Material`) legt seine Buttons als Rezepte fest, nach den Token-Dateien von Compose
Material 3 in Version 41.1.19:

| Variante | Button von Material | Aussehen |
|---|---|---|
| `Primary` | gefüllt | primary und on-primary; steigt beim Hover auf Erhebung 1 |
| `Secondary` | tonal gefüllt | secondary container und on-secondary-container |
| `Outline` | umrandet | 1dp Umriss in outline-variant, Beschriftung in on-surface-variant |
| `Ghost`, `Link` | Text | Beschriftung in primary, 12dp Padding auf jeder Seite |
| `Destructive`, `Tertiary`, `Success`, `Warning`, `Info` | gefüllt, in den Farben der Variante | Material benennt keinen solchen Button: das ist die Wahl des Pakets |

Der Umriss des umrandeten Buttons liegt über dem Button (`Overlay`) und braucht keinen Platz, die Beschriftung sitzt also
dort, wo die der anderen Buttons sitzt.

Hover, Fokus und Druck legen die Farbe der Beschriftung mit 0.08, 0.1 und 0.1 über den Container. Ein deaktivierter
gefüllter oder tonaler Button hat einen Container in on-surface bei 0.1 und eine Beschriftung in on-surface-variant
bei 0.38. Ein Button ist nie schmaler als 58dp. Der erhabene Button ist keine Variante, sondern ein Stil, den Sie
einem Button übergeben, im Namespace `eQuantic.UI.Material`:

```csharp
Button("Save", style: MaterialButtons.Elevated)
```

Der Code von Compose selbst weicht bei drei Werten für deaktiviert von seinen Token-Dateien ab. Die
[README des Pakets](https://github.com/eQuantic/equantic-ui/blob/main/src/eQuantic.UI.Material/README.md) führt sie auf; das Paket zeichnet die Werte der Token-Dateien.

### Abstand

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SpaceScale" src="src/eQuantic.UI.Primitives" -->

Ein `Space` ist ein Abstand, der entweder ein **Schritt** der Skala des Themes oder eine **literale** Zahl ist: `Gap(12)` ist das Literal 12dp, und ein Schritt ist eine Stufe der zehn, die das Theme benennt, `S1` bis `S16`, jede mit ihrem Wert in dp. `IAppTheme.Spacing` liefert diese `SpaceScale`; ein Theme, das keine angibt, erhält `SpaceScale.Default`, das 4dp-Raster, und `SpaceScale.OnGrid(unit)` bildet die Skala eines anderen Rasters: jede Stufe ist die Nummer ihres Schritts mal die Einheit. Die zehn Konstanten `Space.S1` bis `Space.S16` und `Space.Gutter` behalten Namen und Werte, daher bewegt sich kein Bildschirm.

```csharp
// The app's scale on a 6dp grid: its S4 rung is 24dp and its S8 rung is 48dp.
builder.Services.AddUI(ui => ui.UseTheme(
    PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(6))));

// The scale of one section, under the app's own.
new Theme(PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(8)), child)
```

`With(spacing:)` legt die Skala über das Theme, das es umschließt, wie `With` es für jeden Slot tut. Ein Schritt wird gegen das **nächstgelegene** Theme aufgelöst: ein Teilbaum unter einem `Theme` mit anderer Skala wird nach dieser Skala aufgelöst, der Rest der Seite behält die der App.

Was jedes Ziel mit einer Skala macht:

- **Web**: die zehn Variablen `--eq-space-*` werden aus dem Theme der App auf `:root` deklariert und auf dem eigenen Element des Abschnitts erneut (die Klasse `eq-space-scope`), wo die Skala eines `Theme` von der geltenden abweicht. Ein Schritt wird als `var(--eq-space-s4)` geschrieben, daher löst die Kaskade ihn dort auf.
- **Photon**: die Messung hält die Skala des Themes, das dort gilt, wo der Knoten steht, und hat den Auflöser für einen Schritt.
- **E-Mail**: der Durchlauf hat den Auflöser ebenfalls, in Pixeln, da eine E-Mail keine Variablen hat.

Kein Member nimmt ein `Space`: `EdgeInsets`, die Abstände und die inneren Abstände der Komponenten sind Zahlen, und `Space.S4` ist die Konstante 16. Eine Skala deklariert also ihre Variablen und beantwortet `Resolve`, wo man sie fragt, und nichts, was ein Bildschirm zeichnet, bewegt sich mit ihr.

### Die eigenen Records eines Themes

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ThemeValues" src="src/eQuantic.UI.Primitives" -->

Die Slots oben sind das, was jede Oberfläche braucht. Eine Designsprache hat mehr, und eine App hat eigene Werte, und keine geschlossene Liste des Vokabulars fasst sie. Ein Theme trägt sie als **Records**: ein Record aus Daten, den die Sprache oder die App deklariert und den das Theme aus `IAppTheme.Values` beantwortet.

```csharp
public sealed record BrandInks
{
    public ColorToken Forest { get; init; } = new(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB));
    public ColorToken Paper { get; init; } = new(Color.FromRgb(0xFF, 0xFF, 0xFF), Color.FromRgb(0x1C, 0x17, 0x15));
}

public sealed class BrandTheme : IAppTheme
{
    public ThemeValues Values { get; } = ThemeValues.Of(new BrandInks());
    // … the members every theme answers
}
```

Eine Komponente liest einen so, wie sie die Member des Themes selbst liest, auf dem Server, im Browser und auf Photon, und ein Teilbaum überschreibt ihn, wie er einen Slot überschreibt:

```csharp
var forest = context.Theme.Value<BrandInks>().Forest;

// a subtree
Theme(context.Theme.With(values: [inks with { Paper = Color.FromRgb(0xF4, 0xEF, 0xE6) }]), child)
```

- **Eine Farbe folgt den Modi.** Ein so gelesener `ColorToken` folgt Hell und Dunkel und der Kontraststufe auf beiden Zielen, wie jeder andere Token. Im Code einer Seite ist `token.MoreLight` eines Tokens, der kein Bein für erhöhten Kontrast angibt, sein helles Bein, wie in .NET, und `MediumLight`, `MediumDark`, `DiffersAtMore`, `DiffersAtMedium`, `WithMedium` und `Resolve` sind da.
- **Ein fehlender Record scheitert dort, wo er gelesen wird.** `Value<T>()` auf einem Theme, das den Record nicht trägt, wirft eine Ausnahme, die den Record und das Theme nennt. `theme.Values.Get<T>()` antwortet null, wenn jemand nur fragen will.
- **Ein Record wird ganz ersetzt.** `With(values: …)` legt einen Record über den seines Typs; `inks with { Paper = … }` ist das Überschreiben Member für Member, das C# schon hat. Ein Theme trägt einen Record je Typ.
- **Ein Record ist Daten.** Seine Member sind ein `ColorToken`, ein `VariantColors`, ein `TypeStyle`, eine `FontFamily`, ein `Space`, ein `EdgeInsets`, ein `ShadowSpec`, ein `MotionSpec`, eine `Curve`, eine Zahl, ein Flag, ein String, ein Enum, eine Liste davon oder ein Record davon. Nie ein Delegate und nie ein Knoten. Der Build weist einen Record mit einem Member ohne Form auf dem Draht ab, im Web-SDK und im nativen, sodass ein für ein Ziel geschriebener Record auf dem anderen funktioniert: **EQ3108** meldet ihn dort, wo der Typ an `ThemeValues.Of` übergeben oder mit `Value<T>()` gelesen wird, und **EQ2020** meldet ein Lesen, das der Browser nicht beantworten konnte, ein Record eines Pakets, das keine Quellen trägt (siehe [Paketarchitektur](PackageArchitecture-de)).
- **Wie er hinüberkommt.** Der Server schreibt jeden Record unter dem vollen Namen seines Typs in das JSON des Themes, auf dem Draht, den das Ergebnis einer Server Action benutzt, und der Browser belebt ihn beim ersten Lesen mit dem Zwilling des Records selbst wieder; ein zweites Lesen ist dieselbe Instanz. Ein als Methodengruppe aufbewahrtes Lesen, `Func<BrandInks> read = context.Theme.Value<BrandInks>`, ist dasselbe Lesen.
- **Der Textstil eines Slots kommt ganz hinüber.** Der `TypeStyle` eines Komponenten-Slots erreicht den Browser mit seiner Schrift, seiner Neigung, seinem Mono-Flag und seiner fluiden Größe.

#### `MaterialColorRoles`

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

`eQuantic.UI.Material` veröffentlicht die Farbrollen, die es ableitet, unter Materials eigenen Namen, aus `MaterialTheme.Values`, für die Baseline und für einen Seed: `context.Theme.Value<MaterialColorRoles>().InverseSurface`. Es hält `Surface`, `OnSurface`, `SurfaceVariant`, `OnSurfaceVariant`, `Outline`, `OutlineVariant`, `InverseSurface`, `InverseOnSurface`, `SurfaceContainerLow`, `SurfaceContainerHighest`, und `Primary`, `OnPrimary`, `PrimaryContainer` und `OnPrimaryContainer` mit denselben vier für secondary, tertiary und error: die Rollen, die das Paket ableitet, nicht das ganze Schema von Material 3. Die Werte der Baseline sind das von Google veröffentlichte Baseline-Schema, von einem Test gehalten. Das Paket trägt seine Quellen, sodass eine Seite, die eine Rolle liest, den Zwilling des Records erhält und eine App, die keine liest, nichts von Material ausliefert.

## Das Dokument gehört dem Theme

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="ColorToken ScrollbarThumb" src="src/eQuantic.UI.Primitives" -->

Das Theme zeichnet nicht nur die Komponenten, sondern auch die Seite um sie herum: ihre Fläche, ihren
Text, ihre Schrift, die Auswahl, den Platzhalter jedes Feldes und die Scrollleisten. Eine App schreibt
für keines davon CSS.

| Slot | Was er zeichnet | Vorgabe |
| --- | --- | --- |
| `Background`, `TextPrimary` | die Fläche des Dokuments und seinen Text | die des Themes |
| `TextFamily` | die Schrift jedes Textes, der keine benennt | null: die der Plattform |
| `Selection` | den Schleier hinter ausgewähltem Text, auch im Code-Editor | `FocusRing` zu 28 % |
| `OnSelection` | die Farbe des ausgewählten Textes, auch im Code-Editor | null: der Text behält seine eigene |
| `Placeholder` | den Platzhalter eines leeren Feldes | `TextMuted` |
| `ScrollbarThumb`, `ScrollbarTrack` | die Scrollleisten der Seite und die einer Tabelle | `TextMuted` zu 55 %, `SurfaceSubtle` |

Ein Theme, das keinen davon setzt, zeichnet mit diesen Vorgaben. Die eigenen Scrollleisten der Seite
bleiben die des Browsers, bis ein Theme ihre beiden Slots setzt: `scrollbar-color` schaltet das
`::-webkit-scrollbar`-CSS einer App überall ab, wo es gilt, und die des Browsers folgen schon dem
Hell oder Dunkel des Themes. Eine Marke setzt die, zu denen sie eine Meinung hat:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Atkinson Hyperlegible Next");
    public ColorToken Selection => new(new Color(0x1B, 0x5E, 0x4B, 255));
    public ColorToken? OnSelection => new(Color.White);
    // …der Rest delegiert an inner
}
```

Im Web trägt jede Seite das Stylesheet des Themes (das von Photon, wenn die App keins gewählt hat), und es kommt vor dem eigenen CSS der App. Eine Regel, die die App mit `AddStyles` hinzufügt, gewinnt also
jeden Gleichstand mit denen des SDK (siehe [ServerIntegration](ServerIntegration-de#htmlshelloptions)).
Photon füllt sein Fenster mit `Background`, setzt Text in `TextFamily` und zeichnet den Platzhalter
eines Feldes, die Scrollleisten einer Tabelle und die Auswahl des Code-Editors aus denselben Slots.

## Eine Schrift benennen

*Seit **0.2.0-preview.51***  <!-- eq:since 0.2.0-preview.51 symbol="string? Family" src="src/eQuantic.UI.Primitives" -->

Ein Theme benennt die Schriften, in denen es Text setzt.

Drei Eigenschaften, weil sie verschiedene Fragen beantworten. `TypeStyle.Family` ist pro ROLLE, ein
Theme kann also Überschriften in einer Schrift und den Lauftext in einer anderen setzen.
`IAppTheme.TextFamily` ist die Schrift jedes Textes, dessen Rolle keine benennt, und im Web die Schrift
des Dokuments. `IAppTheme.MonoFamily` ist die CODE-Schrift, und sie muss getrennt sein: `Mono` ist eine Eigenschaft
pro KNOTEN, ein Branch-Name ist nichtproportional und das Wort daneben nicht, beide
`TypeRole.Caption`, eine Rolle kann dir also niemals sagen, welcher Text die andere Schrift wollte.

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("IBM Plex Sans");
    public FontFamily? MonoFamily => new("JetBrains Mono");
    public TypeStyle Type(TypeRole role) => role is TypeRole.Display or TypeRole.Heading
        ? inner.Type(role) with { Family = new("Newsreader") }
        : inner.Type(role);
    // …der Rest delegiert an inner
}
```

Ein `Text` darf auch eine für sich selbst benennen, und die Spezifität gewinnt wie überall sonst
hier: ein Stil, der eine Familie BENENNT, behält sie, und ein unbenannter Stil nimmt die Schrift des
Themes, die Code-Schrift, wenn er nichtproportional ist, sonst die Textschrift. Der Text eines Feldes
nimmt sie auf dieselbe Weise.

```csharp
Text("git log", TypeRole.Caption, mono: true)                     // nimmt MonoFamily
Text("git log", TypeRole.Caption, styleOverride: style with { Family = new("Fira Code"), Mono = true })
```

### Eine Schrift, die nicht da ist, wird GEMELDET

Jede Text-Engine ersetzt eine unbekannte Familie, statt sich zu weigern, CoreText, DirectWrite und
Android tun es alle, eine Markenschrift, die der Maschine fehlt, wäre sonst also ein stiller
Unterschied zwischen dem Design und der laufenden App. Photon benennt sie auf der Zeile, die die
Bildzusammenfassung schon verwendet, auf allen vier Shells:

```
[photon] screenshot: out.png — FACE NOT FOUND: IBM Plex Sans
```

Das Web braucht keine Meldung und bekommt keine: das Lowering nennt die benannte Familie vor dem
Stapel, den die Seite ohnehin verwendet hätte, eine nicht verfügbare Familie landet also auf der
eigenen Schrift des Dokuments und nicht auf der Vermutung des Browsers. Zu benennen, WORAUF
zurückzufallen ist, ist das Einzige, was CSS hier besser macht.

**Eine Schrift, die die Maschine nicht hat, liefert die App mit,** samt ihren Dateien: siehe
[Eine Schrift mitliefern](#eine-schrift-mitliefern). Eine ohne Dateien benannte Familie löst sich
nur auf, wenn sie installiert ist.

### Womit eine Familie geschrieben werden darf

Der Name einer Familie ist der einzige freie Text in der Stil-Pipeline, und er landet in einem
`<style>`-Element und in JSON in einem `<script>`-Element. Anführungszeichen sind dort keine
Verteidigung, weder eine CSS- noch eine JSON-Zeichenkette neutralisiert `</style>` oder `</script>`
für den HTML-Parser, eine Familie wird also GEPRÜFT statt maskiert: Unicode-Buchstaben und -Ziffern,
Leerzeichen, und `-`, `_`, `.`, `+`. Eine CJK- oder kyrillische Familie geht durch; alles, was für
CSS, JSON oder HTML etwas bedeutet, nicht, und ein abgelehnter Name wird als Schrift gemeldet, die
dieser Lauf angefordert und nicht bekommen hat, statt still verworfen zu werden.

## Eine Schrift mitliefern

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="record FontFamily(" src="src/eQuantic.UI.Primitives" -->

Eine Schrift, die die Maschine nicht hat, liefert die App mit. Legen Sie ihre Dateien in `Assets/`,
als `.ttf` oder `.otf` (die OpenType-Datei, die jedes Ziel liest), und benennen Sie die Familie im
Theme:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => Fonts.AtkinsonHyperlegibleNext;
    // …der Rest delegiert an inner
}
```

Mehr wird nicht deklariert. Das SDK bettet jede Schriftdatei unter `Assets` in die Assembly der App
ein, liest Familie, Gewichte und Kursive jeder Datei aus der Datei selbst und schreibt `Fonts`, eine
Klasse mit einem Member pro Familie. Eine variable Schrift deckt jedes Gewicht ihrer Achse ab. Eine
Datei, die das SDK nicht lesen kann, stoppt den Build mit EQ4005 (eine Sammlung, eine Webschrift, eine
Datei, die keine Schrift ist), und zwei Dateien, die denselben Schnitt einer Familie beanspruchen,
stoppen ihn mit EQ4006.

Die Familie zu benennen ist das, was sie mitliefert, auf jedem Ziel:

- **Web:** Der Server liefert jede Datei unter einer URL aus, die nach ihrem Inhalt adressiert und als
  unveränderlich zwischengespeichert ist, und deklariert sie mit einer `@font-face`-Regel im
  Stylesheet des Themes. Die aufrechten Dateien der Textschrift werden vorgeladen, jede andere Schrift
  lädt, wenn Text sie zum ersten Mal verwendet. Die Familien von `Fonts` der App werden ebenfalls
  deklariert, damit eine Seite eine davon an einer Aufrufstelle benennen kann.
- **Photon:** Jede Shell registriert die Dateien bei ihrer eigenen Text-Engine, wenn Text die Familie
  zum ersten Mal anfordert (CoreText auf Apple, DirectWrite unter Windows, die Typefaces der Plattform
  unter Android), gelesen aus der Assembly der App. Dem Bundle der App wird nichts hinzugefügt. Text wird in
  der Datei seines Gewichts und seiner Lage gesetzt, oder in der, die ein Browser wählen würde, wenn die
  Familie dieses Gewicht nicht mitbringt. Auf Apple und unter Windows wird eine variable Datei im angeforderten Gewicht auf
  ihrer Achse gesetzt.

Eine Bibliothek, die ein Theme mitliefert, deklariert ihre Schriften selbst, mit den Dateien in ihrer
eigenen Assembly eingebettet unter den Ressourcennamen, die sie ihnen gibt:

```csharp
public static FontFamily Roboto { get; } = new("Roboto",
    new FontFile("Acme.Theme", "Fonts/Roboto-Variable.ttf", 100, 900),
    new FontFile("Acme.Theme", "Fonts/Roboto-Italic-Variable.ttf", 100, 900, Italic: true));
```

Eine Familie, die eine Seite beim Aufruf benennt, lädt, woher sie auch kommt, von Hand gebaut oder aus dem
Katalog einer Bibliothek gelesen: Der Server deklariert sie im Head einer Seite, die er rendert, und die
Runtime deklariert sie, wenn eine Seite, die der Browser baut, zum ersten Mal Text in ihr setzt. Das Web
liefert eine Schrift aus, die das Theme benennt, oder eine, die ein eQuantic-Build eingebettet hat, eine
Schriftdatei unter den `Assets` der App oder einer Bibliothek, die sie referenziert, auf jeder Instanz der
App gleich: Eine Familie über einer Schrift, die eine Bibliothek anders eingebettet hat, fällt im Web auf
die Ersatzschrift zurück, und das Log des Servers sagt, warum. Eine Schrift außerhalb des Stylesheets des
Themes wird unter ihrer Identität ausgeliefert, der Bibliothek und der Ressource mit dem Hash ihrer Bytes
daneben, und jede Instanz beantwortet sie, indem sie die Bibliothek über ihren Namen lädt, wie Photon sie
liest: Eine Bibliothek, die die App nur als Text benennt, in einer als Einzeldatei veröffentlichten App,
wird wie jede andere ausgeliefert. Eine Schrift, die im Browser nicht lädt, nimmt ihre ganze Familie
zurück, wie auf Photon.

### Eine variable Schrift auf Android

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="SetFontVariationSettings" src="src/eQuantic.UI.Native.Shell.Android" -->

Auch auf Android wird eine variable Datei im angeforderten Gewicht auf ihrer Achse gesetzt: Eine SemiBold-Überschrift
in einer mitgelieferten variablen Schrift erscheint dort mit 600, wie auf Apple, unter Windows und im Web.

### Eine Schrift von Google Fonts

Eine Familie von Google Fonts wird in C# deklariert, an beliebiger Stelle der App, und im Theme benannt
wie eine unter `Assets`:

```csharp
[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]
```

Der Build lädt die Datei jedes Gewichts, und die Kursive jedes Gewichts, wenn `Italic` gesetzt ist,
bevor die App kompiliert. Er legt die Dateien unter `obj` ab, außerhalb des Quellbaums, und bettet sie in
die Assembly der App ein, sodass `Fonts.Inter` im Katalog steht und jedes Ziel die Familie aus der App
lädt. Keine Seite fragt Google nach irgendetwas. Eine Familie, ein Gewicht oder eine Kursive, die Google
nicht hat, hält den Build mit EQ4008 an. Familie und Gewichte stehen ausgeschrieben im Attribut, weil der
Build es liest, bevor die App kompiliert (EQ4007).

Der erste Build, der eine Datei lädt, pinnt sie in `fonts.lock.json` neben dem Projekt, mit ihrer URL und
dem Hash ihrer Bytes. Committen Sie die Datei wie `packages.lock.json`: Jeder spätere Build setzt den Text
in denselben Bytes, und ein Rebuild lädt nichts. Wenn Google eine gepinnte Datei ändert, sie nicht mehr
ausliefert oder eine Familie ersetzt hat, der ein Schnitt hinzugefügt wird, hält der Build mit EQ4009 an,
statt den Text der App zu ändern. Um die aktuellen Dateien von Google zu übernehmen, nehmen Sie die Familie
aus `fonts.lock.json`, bauen erneut und committen die neuen Pins.

`FontWeight` benennt die neun Gewichte, von `Thin` (100) bis `Black` (900), und `GoogleFont` nimmt jedes davon.
