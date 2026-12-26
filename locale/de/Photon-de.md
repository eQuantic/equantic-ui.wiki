# Photon: die native GPU-Engine

> 🌐 Diese Seite auf: [English](Photon) · [Português](Photon-pt-BR) · [Español](Photon-es) · [Français](Photon-fr) · **Deutsch**

**Photon** führt eine eQuantic.UI-App in einem nativen Fenster aus. Die Komponenten sind die, die das
Web zeichnet, und Photon zeichnet sie Pixel für Pixel auf der GPU (Metal unter macOS und iOS, Vulkan
unter Android und Windows), ohne WebView und ohne Skia.

```bash
dotnet new equantic-native -n Notes
cd Notes
dotnet run
```

`dotnet run` öffnet ein Fenster auf dieser Maschine. Die App der Vorlage besteht aus zwei Dateien:
`Program.cs` deklariert die App, und `AppShell` ist ihre Wurzel, dieselbe Art von Komponente, aus der
eine Webseite gemacht ist.

```csharp
public partial class Program
{
    public static PhotonApplication CreateApp(string[] args)
    {
        var builder = PhotonApplication.CreateBuilder(args);
        builder.UseTheme(PhotonTheme.Instance);
        builder.Configure(photon =>
        {
            photon.Title = "Notes";
            photon.Width = 900;
            photon.Height = 620;
        });
        return builder.Build().UseRoot<AppShell>();
    }
}

public sealed class AppShell : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.Background },
            Column(gap: Space.S4, main: MainAlign.Center, cross: CrossAlign.Center, children:
            [
                Text("Notes", TypeRole.Heading),
                Text($"Pressed {_count} times"),
                Button("Count up", onPressed: () => SetState(() => _count++)),
            ]));
}
```

Unter `dotnet watch run` zeichnet eine Änderung an `Build` das Fenster mit unversehrtem Zustand neu
([Hot Reload](#hot-reload-dotnet-watch-run-und-die-app-folgt)).

Der Rest der Seite ist das, was einer nativen App eigen ist: [das Fenster, und das Zurück und die
Tastatur eines Telefons](#die-shells-photon-in-einem-echten-fenster),
[auf einem Simulator laufen](#heute-auf-einem-simulator-oder-emulator-laufen),
[eigene Pixel zeichnen](#eigene-pixel-zeichnen-canvas), [Bewegung](#bewegung-die-meint-was-sie-sagt),
[eine macOS-App ausliefern](#eine-macos-app-ausliefern-das-app-bundle) und
[was ein Screenreader hört](#accessibility-der-semantikbaum). Wie die Engine zeichnet, von ihrer
Architektur bis zu ihren Shadern und den Zahlen, an denen sie gemessen wird, steht in
[Interna der Photon-Engine](PhotonInternals-de).

## Die native Spur ist in 1.0 experimentell

1.0 verspricht die Web-Spur: eine App, die dagegen geschrieben ist, kompiliert weiter und antwortet
über die 1.x-Linie hinweg gleich. Die native Spur ist noch nicht versprochen (*Seit
0.2.0-preview.64*). Ihre Assemblys, jede `eQuantic.UI.Native.*`, tragen .NETs
`[Experimental("EQX0001")]`, und ihre API darf sich in einer Nebenversion ändern.

Eine mit `eQuantic.UI.Sdk.Native` gebaute App schreibt dafür nichts. Das native SDK zu wählen heißt
die Spur zu wählen, also unterdrückt das SDK EQX0001, und eine Veröffentlichung sagt es einmal. Ein
Projekt, das keine Photon-App ist und eine native Assembly verwendet, bricht seinen Build mit EQX0001,
bis es in seinem eigenen Projekt sagt, dass es das will:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Die Komponenten, die eine Photon-App platziert, sind die des Vertrags, dieselben, die das Web zeichnet.
Was das Versprechen noch nicht abdeckt, ist, wie die native Spur sie zeichnet, und die eigene API der
Spur.

## Die Shells: Photon in einem echten Fenster

**macOS** (`eQuantic.UI.Native.Shell.MacOS`): ein NSWindow, das eine CAMetalLayer beherbergt, **null Pakete von Dritten**, nur schlanke, typisierte AppKit-Bindungen über `objc_msgSend`. Das Metal-Backend kodiert jedes Bild direkt in das Drawable der Schicht (Pipeline-Cache je Pixelformat, BGRA8Unorm für Fenster); `PhotonHost.RenderScale` rasterisiert mit `backingScaleFactor`, während Layout und Eingabe in dp bleiben (Retina). Maus-, Scroll- und Tastaturereignisse des Betriebssystems werden in die gewöhnliche Eingabekette geroutet, also verhalten sich Druckbilder, Hover-Diffs und verankerte Menüs genau wie in den Tests. Echter San-Francisco-Text und echte Pack-Icons rendern auf dem Bildschirm. Zwei kopflose Modi brauchen überhaupt kein Fenster: `--Eq:Photon:MaxFrames 120` präsentiert so viele Bilder und endet, und **`--Eq:Photon:ScreenshotPath out.png`** (mit `--Eq:Photon:Mode Dark` für die andere Palette) rendert EIN beruhigtes Bild über das Referenz-Backend mit denselben CoreText-Metriken. Das ist der Screenshot-Schritt der CI und der Weg, einen Treuevergleich gegen eine Designübergabe zu prüfen. `Run()` außerhalb des Hauptthreads aufzurufen sagt es in .NET-Begriffen, statt in AppKit zu sterben. Ändere die Fenstergröße frei: der Host übernimmt den Viewport mit allem Zustand unversehrt.

**Keiner der beiden kopflosen Modi sagt dir, dass die App funktioniert hat, und das lohnt es zu
verstehen, bevor man eine Prüfung darauf baut.** Eine Komponente, die wirft, wird EINGEFASST: ihr
Teilbaum wird durch eine kleine rote Oberfläche ersetzt und die App läuft weiter, was eine
ausgelieferte App tun soll. Jedes automatische Signal stellt sich auf die Seite der Einfassung: die
Bilder werden präsentiert, der Exit-Code ist null, und die Accessibility-Zahl STEIGT, weil die
Einfassungsoberfläche eigenen Text hat.

Also benennt die Bildzusammenfassung, was eingefasst wurde:

    [photon] frames presented: 6 — CONTAINED: TitleBar

Namen, keine Zahl: eine Komponente, die wirft, wirft in jedem Bild, also meldet eine Zahl die
Bildrate und begräbt die eine Tatsache, die zählt. Sie wird in beiden kopflosen Modi gedruckt, und
`--Eq:Photon:StrictRender true` lässt den Prozess mit einem Code ungleich null enden, solange etwas
eingefasst ist: standardmäßig aus, weil die Einfassung in einer ausgelieferten App richtig ist und ein
Exit-Code nicht der Ort ist, an dem ein Nutzer davon hört, und an für einen Selbsttest oder eine
CI-Schranke, wo das Gegenteil gilt.

**iOS** (`eQuantic.UI.Native.Shell.iOS`): `PhotonApp.Run` ist der Einstiegspunkt; dieselbe Engine präsentiert über Metal.

Die App läuft unter dem Szenen-Lebenszyklus, ohne den eine mit dem iOS-27-SDK gebaute App nicht starten
kann, und auf Xcode 27 wird jede App mit diesem SDK gebaut, welches .NET-Pack auch auflöst. Das SDK
deklariert das Szenen-Manifest in der Info.plist der App und der `PhotonSceneDelegate` der Shell
besitzt das Fenster, also schreibt die App keinen Delegaten und keinen plist-Schlüssel. Der Bildschirm
lebt für den Prozess statt für die Szene: wenn das System eine Szene im Hintergrund trennt und eine
neue verbindet, kommt die App auf der Seite zurück, die sie verlassen hat, mit ihrem Zustand. Im
Hintergrund zeichnet die Shell nichts, und das erste Bild zurück ist ein frisches.

**Android** (`eQuantic.UI.Native.Shell.Android`): die App stellt `CreateApp` bereit (kein `Main`); die Präsentation geht über **Vulkan** (das Referenz-Backend ist der Rückfall).

Der Host lebt mit der AKTIVITÄT, nicht mit ihrer Oberfläche. Android zerstört die Oberfläche jedes Mal,
wenn die App den Bildschirm verlässt (Home, eine andere App davor, der Bildschirm, der ausgeht), und die
Shell gibt dann nur frei, was ihr präsentierte: die Swapchain, das Fenster, das Backend. Die App kommt
auf dem Bildschirm zurück, auf dem sie war, mit ihrem Zustand. Eine Drehung, ein Wechsel in den
Dunkelmodus, eine angeschlossene Tastatur oder eine Dichteänderung erzeugt die Aktivität ebenfalls
nicht neu: der generierte Starter deklariert sie als die seinen, und der Host folgt der neuen Größe,
Palette und Skalierung. Die Swapchain wird in der neuen Größe des Fensters neu gebaut und deklariert
ihre Bilder aufrecht, also dreht der Compositor sie auf das Panel: ein gedrehtes Telefon mit der App
davor zeigt denselben Bildschirm, richtig herum gezeichnet und das Fenster füllend.

### Das Zurück des Systems

Das Zurück der Plattform schließt, was offen ist. Jede Schicht, die sich verwerfen lässt, bindet schon
Escape (ein verwerfbarer `Dialog`, ein `BottomSheet`, ein `Drawer`, ein offenes Menü oder ein offener
Auswähler, das kompakte Detail eines `ListDetail`). `PhotonHost.Back()` führt diese Bindung aus, und
`PhotonHost.CanGoBack` sagt, ob es eine gibt. Ein Feld in einer Schicht geht mit ihr. Eine laufende
Bearbeitung nimmt kein Zurück, und ein Fokusring allein auch nicht, wie ein fokussiertes `TextField` in
Flutter kein Zurück hält: auf einem Telefon hat die Tastatur das erste Zurück schon damit verbraucht,
nach unten zu gehen und das Caret zu behalten, und ein Zurück, das dann nur das Caret oder einen Ring
wegnähme, würde sich wie ein verschluckter Druck lesen.

Eine App, die vorausschauendes Zurück deklariert, wird VOR dem Ende der Geste gefragt: das System
zeichnet den Startbildschirm unter dem Finger, wenn die App sich nicht für das Zurück registriert hat.
Also registriert sich die Shell nur, solange `CanGoBack` wahr ist, und liest es nach jedem Bild neu;
mit nichts Offenem gehört das Zurück dem System und verlässt die App, wie in jeder Android-App. Die
Aktivität des generierten Starters deklariert vorausschauendes Zurück, also schreibt die App dafür
nichts, und Android 14 und später lesen diese Deklaration. Android 12 und früher liefern stattdessen die
Zurück-TASTE, und Android 13 auch, das die Deklaration nur von der Anwendung liest, wo .NET für Android
kein Attribut hat, um sie zu schreiben. Die Shell routet die Taste zum selben `Back()`, also wird ein
Druck nie zweimal behandelt.

### Die Tastatur des Telefons

Ein `TextEntry` (ein `TextInput`, ein `SearchField`), eine Code-Oberfläche oder ein Blatt auf einem
Telefon anzutippen öffnet die Tastatur der Plattform, und das Ende der Bearbeitung schließt sie. Die App
schreibt dafür nichts: das Feld, das sie schon hat, ist, was die Tastatur bearbeitet.

Die Tastatur eines Telefons bearbeitet ein DOKUMENT, statt Tasten zu senden: sie liest den Text um das
Caret, ersetzt das Wort, das sie autokorrigiert hat, markiert das Wort, für das sie vorschlägt, nimmt
eine Wischeingabe oder ein Diktat. Also übergeben die Shells dem Host den ganzen neuen Zustand des
Feldes, ein `TextEditingValue` (den Text, die Auswahl und die Komposition, Flutters Namen), über
`PhotonHost.UpdateEditingValue`, und die App hört den neuen Text einmal, über `OnChanged`, wie beim
Tippen. Das Wort, das komponiert wird, ist IM Wert und wird unterstrichen gezeichnet, also filtert eine
Suche, während das Wort getippt wird. Eine App, die den Wert umschreibt (eine Maske, eine
Längenobergrenze), beendet die Komposition, und der Tastatur wird es gesagt. `TextInputSession` hält die
beiden im Schritt: nach jedem Bild sagt sie, ob die Tastatur öffnet, auf einem anderen Feld neu
beginnt, schließt oder einen Wert nimmt, den die App geändert hat, und sie schickt der Tastatur nie
eine Bearbeitung zurück, die die Tastatur gemacht hat. Eine Code-Oberfläche und ein Blatt behalten
ihren Text für sich und nehmen die Tasten und den bestätigten Text der Tastatur, wie auf einem Desktop,
also wird Code nie autokorrigiert.

Der Bereich der Tastatur ist `PhotonHost.ViewInsets`, Flutters `MediaQuery.viewInsets`. Der Baum
layoutet darüber, der sichere Bereich, den sie bedeckt, zählt einmal, und ein Bild, das kürzer
gelayoutet ist als das letzte (die Tastatur, die hochkommt, eine Drehung, ein geteilter Bildschirm),
scrollt das bearbeitete Feld in das, was bleibt. Wo nichts scrollt (ein Formular, das nicht in das
passt, was die Tastatur lässt, ein Telefon auf der Seite), wird der Bildschirm gehoben, bis das Feld
zu sehen ist, wie Android es für ein Fenster ohne etwas zu Scrollendes tut, und kommt mit der Tastatur
wieder herunter. Ein Feld in einem `ScrollView` ist Sache der Scroll-Ansicht, es in den Blick zu holen,
und eines, das die Person unter die Tastatur scrollt, bleibt dort, wie in Flutter. Setze ein Formular
in einen `ScrollView`, wenn sein oberer Rand erreichbar bleiben muss, während ein Feld bearbeitet wird.

Die Aktionstaste der Tastatur auf einer einzelnen Zeile (Fertig) sendet das Feld ab, wie Enter es tut,
und räumt dann die Tastatur mit der Bearbeitung weg.

- **Android**: die Surface-View antwortet der Tastatur mit einer Eingabeverbindung über einen Spiegel
  des Feldes, für sie beschrieben: ein Feld, das verbirgt, was getippt wird, wird nicht gelernt und
  nicht vorgeschlagen, eine einzelne Zeile endet auf der Fertig-Taste der Tastatur, und eine
  Code-Oberfläche oder ein Blatt ist kein Dokument. Das erste Zurück verbirgt die Tastatur und das Feld
  behält sein Caret, und ein Antippen darauf holt die Tastatur zurück. Zurück mit heruntergefahrener
  Tastatur schließt eine offene Schicht oder verlässt die App, wie es das von einem nativen Feld aus
  tut ([Das Zurück des Systems](#das-zurück-des-systems)).
- **iOS**: eine unsichtbare Textansicht am Caret nimmt die Tastatur, also lässt UIKit Autokorrektur,
  Vorschläge, Diktat und Komposition dagegen laufen, wie es das für seine eigenen Felder tut, und die
  Kandidatenleiste erscheint am Feld.
- Eine an ein Telefon oder ein Tablet angeschlossene Hardware-Tastatur erreicht den Host wie auf einem
  Desktop: Pfeile, Tab, Escape und die Kurzbefehle der App, und der Akzent einer Tottaste verbindet
  sich mit dem nächsten Buchstaben (´ und dann a ergibt á), was Android dem Editor überlässt und die
  Shell tut. Ihr Kopieren, Ausschneiden und Einfügen geht über die Zwischenablage des Systems, dasselbe
  `ITextClipboard`, um das der eigene Kopieren-Knopf einer Seite bittet
  ([Fähigkeiten](Capabilities-de)).

## Hot Reload: `dotnet watch run`, und die App folgt

Lass eine beliebige Photon-App unter `dotnet watch run` laufen, ändere einen `Build`-Körper, speichere,
und das Fenster zeichnet sich mit dem neuen Code und ALLEM Zustand unversehrt neu, innerhalb eines
Ticks. Kein SDK-Befehl, keine Konfiguration: die Verrohrung wird in
`eQuantic.UI.Native.Components` ausgeliefert und jeder Host meldet sich bei seiner Konstruktion an.

Die Architektur hat durch Konstruktion die Gestalt von Hot Reload:

- ein Hot Reload baut im nächsten Bild jede Komponente neu, also wirkt ein geflickter `Build`-Körper
  einfach dort;
- der Zustand der Komponente lebt auf der Instanz, die ihre Position behält, nicht in den Objekten,
  die eine Änderung ersetzt, also muss nichts migriert werden. Drei Klicks Zählerzustand überleben ein
  Neuladen, weil nichts sie angefasst hat.

`PhotonHotReload` (der `[MetadataUpdateHandler]`) liefert das fehlende Stück, das nächste Bild selbst,
denn ein untätiges Fenster präsentiert nichts und eine Metadaten-Aktualisierung kommt ohne angehängtes
Eingabeereignis an. Es tut genau zwei Dinge:

1. es weckt jeden lebenden Host über einen bool, den die Renderschleifen schon abfragen (macOS
   innerhalb von 50 ms, die Telefone bei ihrer nächsten vsync), und
2. es erhöht eine GENERATION, die der Host **auf seinem eigenen Renderthread** vergleicht, um die
   Inhalts-Caches einmal fallen zu lassen (Textraster, Icons, Bilder). Die Schlüssel sind der Inhalt,
   also würden die meisten Änderungen sie verfehlen, aber ein geflickter Rasterisierer oder ein
   geänderter Icon-Pfad ist genau die Änderung, die ein Mensch macht, während er Visuelles abstimmt.
   Nichts wird vom Thread des Handlers aus verändert.

Grobe Änderungen (neue Typen, geänderte Signaturen) sind Sache der Laufzeit, sie abzulehnen.
`dotnet watch` antwortet darauf mit einem Neustart, was richtig ist und vom Framework nichts braucht.

Eine App, die getrimmt oder vorab kompiliert (AOT) veröffentlicht, behält das: eine Änderung erreicht
eine laufende App über den Startup-Hook von .NET, den Trimming abschaltet, und das SDK lässt ihn für
den Debug-Build an, den `dotnet watch` ausführt, während eine Veröffentlichung wie üblich getrimmt wird.
Jede Änderung sagt auf der Konsole der App, wie lange sie bis zum Fenster brauchte:
`[eQuantic.HotReload] drew the edit 12ms after it was applied`.

Mobil: dasselbe Register bedient die iOS- und Android-Hosts (ihre vsync-Ticks fragen denselben bool
ab), also funktioniert Hot Reload im SIMULATOR. Ein physisches Gerät braucht, dass `dotnet watch` den
Prozess erreicht, und das ist eine Frage des Auslieferungskanals, keine des Frameworks.

### Heute auf einem Simulator oder Emulator laufen

Nur die Desktop-Schleife ist heute ein Befehl (`dotnet run`, `dotnet watch run`); die Telefone sind ein
Rezept von Hand. Was funktioniert, und die Fallen, die du kennen solltest:

- **Die Xcode-Versionsprüfung ist standardmäßig aus.** .NET für iOS lehnt den Build ab (E0191), sofern
  das `MAJOR.MINOR` des installierten Xcode nicht dem gleicht, das sein SDK-Pack empfiehlt, ein
  Versionsvergleich, keine Fähigkeitsprüfung. Das „richtige“ Xcode zu installieren erledigt es auch
  nicht: WELCHES Pack auflöst, entscheidet das Workload-Manifest, nicht das Xcode, das du hast, also
  löst eine Maschine mit Xcode 27.0 und den Packs 26.0, 26.5 und 27.0 dennoch 26.5 auf und wird
  aufgefordert, Xcode 26.6 zu holen. Das SDK setzt `ValidateXcodeVersion=false` für das
  iOS-Zielframework, und nur dann, wenn du es nicht getan hast: setze
  `<ValidateXcodeVersion>true</ValidateXcodeVersion>` in deine csproj, um den Vergleich zurückzuholen.
  Eine Toolchain, die wirklich nicht bauen kann, scheitert dennoch, mit dem Fehler dessen, was
  gescheitert ist.
- **iOS-Simulator**: `xcrun simctl boot <udid>`, dann
  `dotnet build -f net10.0-ios -r iossimulator-arm64 -c Release` (ein Debug-Build installiert ein
  `.app` ohne Assemblys und stürzt beim Start ab), `xcrun simctl install booted <path>.app`,
  `xcrun simctl launch booted <bundle id>`. `Console.WriteLine` geht unter iOS NIRGENDWOHIN: lies das
  vereinheitlichte Protokoll (`xcrun simctl spawn booted log show --last 45s --predicate
  'processImagePath CONTAINS "<App>"'`). Startargumente erreichen `Main` nie; die Konfiguration reist
  als Umgebung (`SIMCTL_CHILD_Eq__Photon__MaxFrames=90 xcrun simctl launch …`). Ein Absturz mit „AOT module
  … out of date“ nach dem Neubau einer Shell bedeutet veraltete `obj/` und `bin/` für das iOS-TFM:
  lösche sie.
- **Android-Emulator**: starte ihn mit **`-gpu host`**: mit `swiftshader_indirect` gibt es kein Vulkan,
  Photon fällt auf das Software-Referenz-Backend zurück, der UI-Thread klebt bei 100 % und jede
  Accessibility-Abfrage läuft in eine Zeitüberschreitung. Baue
  `-c Debug -p:EmbedAssembliesIntoApk=true` (sonst trägt das APK keine Assemblys), dann
  `adb install -r` und `adb shell am start`. Die Konfiguration reist über eine
  `@(AndroidEnvironment)`-Datei (`Eq__Photon__MaxFrames=90`); `setprop debug.mono.env` nicht. Was die
  Bildschirmtastatur und die Shell einander sagen, wird nach
  `adb shell setprop log.tag.PhotonInput DEBUG` protokolliert, ab der nächsten Änderung
  (`adb logcat -s PhotonInput`). Ein Feld, das verbirgt, was getippt wird, zeigt nur, wie lang sein
  Text ist.

## Eigene Pixel zeichnen: `Canvas`

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

Alles andere im Vokabular ist aus Knoten zusammengesetzt, was für eine Benutzeroberfläche richtig und
für eine Visualisierung falsch ist: ein Sunburst über eine Million Dateien, eine physikgetriebene Menge
von Blasen, ein Diagramm, dessen Geometrie aus Daten neu berechnet wird, die nicht aufhören. Das ist
ARITHMETIK über einen Kasten, und sie als tausende zurückbehaltene Knoten auszudrücken bezahlt einen
Abgleichdurchgang dafür, zu sagen, was eine Schleife direkt sagen könnte.

```csharp
Canvas(painter =>
{
    foreach (var slice in slices)
        painter.FillAnnularSector(cx, cy, slice.Inner, slice.Outer, slice.Start, slice.End, slice.Ink);
},
onPointerMove: p => Highlight(SliceAt(p.AngleFrom(cx, cy), p.DistanceFrom(cx, cy))),
label: "Disk usage by folder")
```

**Der Zeiger kommt in den Koordinaten des CANVAS an**, und das macht den Treffertest zu dem der App:
polar für einen Sunburst, je Teilchen für eine Simulation. Die Engine übergibt den Punkt und gibt nicht
vor zu wissen, was dort gezeichnet wurde. Ein Druck fängt ein, also gehört ein Ziehen, das den Kasten
verlässt, weiterhin dem Canvas; ein Canvas ohne Handler registriert überhaupt keine Region, also
verschluckt reine Zierde auf Photon nie den Druck darunter. Im Web bleibt dieser Druck auf der Zeichnung,
wie auf jedem Bild.

**Das Vokabular des Malers ist das der ENGINE**, abgerundete Rechtecke, Kreise, Ringsektoren, Striche,
und es gibt keine beliebigen Pfade, denn Photon ist ein SDF-Rasterisierer und eine Pfad-Engine ist eine
Grenze für v2. Diese Beschränkung ist es, die ein zweites Ziel kostenlos kauft: dieselben Aufrufe werden
im Web zu inline SVG, also wird eine Visualisierung einmal geschrieben. Entartete Eingabe zeichnet nach
den eigenen Regeln der Engine nichts (ein nicht positiver Außenradius, ein Endwinkel am Anfang oder
davor, ein Innenradius, der den Außenradius erreicht), und beide Ziele sind gegen diese Regeln
festgenagelt statt gegeneinander.

### Ein Ziehen auf einem Touchscreen gehört dem Canvas

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

Ein Canvas, dessen Handler einem Ziehen
folgen, ein `onPointerDown` und ein `onPointerMove`, beansprucht den Finger im Web (`touch-action:
none`), damit ein Telefon die Seite nicht unter dem Ziehen scrollt und den Zeigerstrom abbricht, dem
die Handler folgen. Eines, das nur überfahren wird (der Tooltip eines Diagramms) oder nur einen
Druck annimmt, überlässt den Finger der Seite, also fängt ein Diagramm, das so breit ist wie der
Bildschirm, sein Scrollen nie ein. Photon leitet die Berührung bereits an die Region des Canvas.

### Ein Druck, der ohne Loslassen endet, wird abgebrochen

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="OnPointerCancel" src="src/eQuantic.UI.Primitives/Nodes/CanvasNode.cs" -->

Ein Druck, den das Canvas angenommen hat, kann ohne
Loslassen enden: das System nimmt den Zeiger weg, ein zweiter Druck geht nieder, während der erste noch verfolgt
wird, der Browser macht aus einer Berührung ein Scrollen, oder im Web
verliert der Druck seine Erfassung, unter anderem wenn das Element des Canvas die Seite verlässt. `onPointerCancel` wird einmal aufgerufen, an Stelle
des Loslassens, und kein Loslassen folgt, sodass ein Ziehen, das das Canvas zeichnet (eine Auswahl, ein Strich, ein
eigener Schieberegler), verworfen wird statt offen zu bleiben. Ein Canvas, das nur auf den Abbruch hört, nimmt den
Druck an, wie eines, das auf irgendetwas hört.

```csharp
Canvas(painter => DrawSelection(painter, selection),
    onPointerDown: p => selection = Selection.From(p),
    onPointerMove: p => selection = selection?.To(p),
    onPointerUp: _ => Commit(selection),
    onPointerCancel: () => selection = null)
```

## Was eine Photon-App vom System übernimmt

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Jede Shell nennt beim Start der App alle vier Einstellungen von [`SystemSettings`](DesignSystem-de#die-einstellungen-der-person-modus-kontrast-weniger-bewegung-und-textgröße) und folgt jeder, die ihre Plattform ankündigt, solange die App läuft, ohne Neustart und ohne Zustandsverlust. Die App schreibt nichts. Das Einzige, was sie festlegen kann, ist der Modus (`PhotonOptions.Mode`), den der des Systems nie ersetzt, und ein Modus, auf den die App über `IThemeController` gewechselt hat, gilt, bis die App wieder wechselt: Weder der eigene Moduswechsel des Systems noch die Änderung einer anderen Einstellung nimmt ihn zurück, und `Apply(null)` folgt wieder dem System. Eine Komponente, die den Modus zeigt, liest ihn als `context.AppMode` ([Eine Komponente zeigt den Modus](DesignSystem-de#eine-komponente-zeigt-den-modus)).

| | Modus | Kontrast | Weniger Bewegung | Textgröße |
|---|---|---|---|---|
| **iOS** | der Trait des Bildschirms | Kontrast erhöhen, ein Trait | Bewegung reduzieren, verfolgt über seine Benachrichtigung | Dynamic Type: die Größe von Body bei der Größe der Person im Verhältnis zu Body im Standard |
| **Android** | der Nachtmodus, eine Konfigurationsänderung, die die Activity selbst behandelt | die Kontraststufe, ab Android 14: `Medium` ab 1/3 und `More` ab 2/3 | „Animationen entfernen“, gelesen am eigenen Schalter der Animatoren | die Schriftskala, eine Konfigurationsänderung, die die Activity selbst behandelt |
| **Windows** | die Hell- oder Dunkel-Einstellung der Apps | die Funktion für hohen Kontrast | abgeschaltete Animationseffekte des Clientbereichs | die Einstellung der Textgröße |
| **macOS** | das effektive Erscheinungsbild des Fensters | Kontrast erhöhen | Bewegung reduzieren | 1, da macOS einer App keinen öffentlichen Zugriff auf die Textgröße der Person bietet |

- **iOS** folgt Modus, Kontrast und Textgröße über eine einzige Registrierung für die drei Traits (der Callback für Trait-Änderungen unterhalb von iOS 17).
- **Android** folgt dem Schalter der Animatoren über den Listener der Dauerskala ab Android 13 und einen Beobachter der Einstellung darunter und liest alle vier erneut, wenn die Activity fortgesetzt wird. Eine Änderung der Schriftgröße baute die Activity neu, und mit ihr Bildschirm und Zustand der App, weil der generierte Launcher sie nicht behandelte; er behandelt `FontScale` jetzt selbst, die App bleibt also auf dem Tab, auf dem sie war.
- **Windows** liest alle vier erneut, sobald das System meldet, dass sich eine Einstellung oder das Theme geändert hat, und die Titelleiste folgt dem Modus.
- **macOS** folgt dem Modus, dem Kontrast und der reduzierten Bewegung, solange das Fenster offen ist: AppKit teilt der Content View des Fensters mit, dass sich ihr effektives Erscheinungsbild geändert hat, und der Workspace meldet, dass sich seine Anzeigeoptionen der Bedienungshilfen geändert haben. Die Schriftskala bleibt 1: macOS hat eine Einstellung für die Textgröße (Systemeinstellungen > Bedienungshilfen > Anzeige > Textgröße), die für die dort aufgeführten Apps, alle von Apple, und für die Oberflächen des Systems selbst gilt, und Apple gibt keiner anderen App einen öffentlichen Zugriff darauf oder eine Meldung über ihre Änderung.
- **Das Web** fragt den Browser einmal nach `prefers-reduced-motion` und folgt seinem Änderungsereignis ([Eine Komponente bittet um weniger Bewegung](DesignSystem-de#eine-komponente-bittet-um-weniger-bewegung)).

Jede Textrolle wächst so, wie ihr Theme es angibt ([Wie eine Rolle wächst](DesignSystem-de#wie-eine-rolle-mit-der-textgröße-der-person-wächst)), sodass eine Rolle mit Obergrenze nie darüber hinauswächst. Eine Komponente liest die Einstellung, die sie braucht, als `context.ReducedMotion` und `context.TypeScale`.

### Die Funktion, mit der die Plattform Schrift bemisst

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

Die Textgröße, die eine Shell ihrem Host übergibt, ist ein `TypeScale`: der Faktor und die Größe, die die Plattform selbst einem Text gegebener Größe gibt (`SizeOf`). Ein Stil, der nach `TypeScaling.Platform` wächst, wird auf diese Antwort gesetzt, es gilt also die Kurve der Plattform selbst.

| Shell | Faktor | Die Größe eines Textes |
|---|---|---|
| **iOS** | die Body-Größe bei den Traits des Bildschirms geteilt durch die Body-Größe bei Standard-Textgröße | worauf `UIFontMetrics.default` die Größe skaliert |
| **Android** | der Font-Scale der Konfiguration | was `TypedValue.applyDimension` für so viele skalierte Pixel antwortet |
| **Windows** | die Einstellung der Textgröße | die Größe mal den Faktor |
| **macOS** | 1 | die Größe selbst |

Android 14 skaliert Schrift nicht mehr mit einer einzigen Zahl: bei einem Font-Scale von 1,3 wird ein Text von 14dp auf 18,8 gesetzt, einer von 45dp bleibt bei 45. Unter Android 14 ist die Antwort die Größe mal den Faktor. Eine Änderung der Textgröße erreicht den nächsten Frame als neuer `TypeScale`, ohne Neustart. Eine von Hand gebaute Shell nennt `TypeScale.Proportional(factor)` oder `TypeScale.OfPlatform(factor, size)` und hält `size` in einem Feld, damit zwei Lesungen bei gleicher Textgröße gleich sind.

## Bewegung, die meint, was sie sagt

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

Ein `BoxStyle.Transition` gleitet auf Photon, wie es im Web gleitet. Farben, Deckkraft, die
Komponenten der Transformation, der Elevationsschatten und eine feste Größe interpolieren alle unter
der eigenen Spezifikation des Kastens, seiner Dauer, seiner Verzögerung, seiner Kurve, und ein Kanal,
den der Autor aus `Channels` ausgelassen hat, springt, über denselben Aufruf.

```csharp
new Box(new BoxStyle
{
    Background = hovered ? theme.SurfaceSubtle : theme.Surface,
    Elevation = hovered ? 3 : 1,
    Transition = TransitionSpec.Of(StyleChannels.Colors | StyleChannels.Shadow, Motion.State),
})
```

Zwei Folgen, die es zu nennen lohnt, weil keine offensichtlich ist:

- **Der Schatten wächst, statt getauscht zu werden.** Eine Karte, die von Elevation 1 auf 3 steigt,
  interpoliert Versatz, Weichzeichnung, Ausbreitung und Farbe; eine, die auf 0 fällt, BLENDET AUS, was
  `if (Elevation > 0)` nie zeichnen könnte. Stufe 0 ist eine echte Spezifikation, null Geometrie,
  transparente Farbe, also gibt es keinen Sonderfall.
- **Eine gleitende Größe wird im interpolierten Wert gelayoutet**, also folgt alles, was hinter ihr
  liegt: der Umbruch des Kindes, der Anteil der Geschwister an der Zeile. Das ist, was
  `transition: width` in einem Browser tut, und darum lebt der Size-Kanal im Layout und nicht im Malen.

Eine benannte Kurve bedeutet auf beiden Zielen dasselbe: der Löser tut, was Browser tun, also ist
`Motion.Press` auch auf Photon CSS' `cubic-bezier(.2,0,0,1)`. Der Löser, `CurveEvaluator`, ist der des
Hosts: im Web ist eine Transition eine CSS-Zeitfunktion, also liefert die
Laufzeit keinen Zwilling davon, und eine Komponente, die ihn benennt, bricht den Build mit `EQ2010`
(*seit 0.2.0-preview.61*).

## Eine macOS-App ausliefern: das `.app`-Bundle

*Seit **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

Ein mit `eQuantic.UI.Sdk.Native` unter macOS gebauter Desktop-Kopf kommt als ANWENDUNG heraus, nicht
als Prozess mit einem Fenster: nach `Build` schreibt das SDK `<ApplicationTitle>.app` neben die
Build-Ausgabe, die `Info.plist` aus dem Projekt (`ApplicationTitle`, `Version`, die Bundle-id aus
`EqBundleId`, standardmäßig `com.equantic.<assemblyname>`), das Icon aus demselben
`Assets/AppIcon`, das die Telefone versorgt, das aus der Assembly gelesene Fähigkeitsmanifest, und
signiert es ad hoc unter diesem Bezeichner. Steig mit
`<EqMacAppBundle>false</EqMacAppBundle>` aus.

### Eine Id auf jeder Plattform

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

`EqBundleId` ist die Id der App, wo immer sie ausgeliefert wird: der Bundle-Identifier des Macs und des iPhones und das
Package von Android.

```xml
<PropertyGroup>
  <EqBundleId>com.acme.wallet</EqBundleId>
</PropertyGroup>
```

Der Name, den .NET dafür hat, `ApplicationId`, bekommt denselben Wert, und eine App, die nur diesen setzt, hat ebenfalls
überall dieselbe Id. Zwei verschiedene Ids halten den Build an ([`EQ4014`](Diagnostics-de)). Eine App, die auf einer
Plattform unter einer anderen Id erscheint, gibt `EqBundleId` eine `Condition` auf das `TargetFramework`.

Eine App, die keine setzt, ist `com.equantic.` und der Name ihrer Assembly in den Zeichen, die beide Systeme annehmen:
Kleinbuchstaben, Ziffern und Punkte, also ist `My_App` `com.equantic.myapp`. Ein Build für ein Telefon oder einen Mac, der
nicht Debug ist, warnt davor ([`EQ4015`](Diagnostics-de)): Setze deine, bevor die App in einen Store oder zu einem Kunden
kommt, denn danach ändert sich eine Id nicht mehr.

### Eine App signieren, die du wirklich ausliefern kannst

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

Ad hoc ist für die Entwicklung richtig und ehrlich darüber, was es ist: es beweist nichts über die
Herkunft. Ein VERÖFFENTLICHTER Build sagt, wer er ist, und in dem Moment, in dem er das tut, wendet
macOS die gehärtete Laufzeit an, die Dinge standardmäßig verbietet und sie nicht höflich ablehnt. Code,
der eines davon braucht, wird nicht abgewiesen, der Prozess wird getötet.

```xml
<EqSigningIdentity>Developer ID Application: Your Org (TEAMID)</EqSigningIdentity>
```

Diese eine Eigenschaft ist der ganze Schalter: sie ersetzt die Ad-hoc-Signatur und schaltet die
gehärtete Laufzeit mit ihr ein (`EqHardenedRuntime` überschreibt diese Vorgabe in beide
Richtungen).

Was dein eigener Code braucht, sagt er in C#, am Builder, neben allem anderen, das er deklariert:

```csharp
builder.Entitlements.RequireNetworkClient();
builder.Entitlements.RequireUserSelectedFiles();
```

**Was die .NET-LAUFZEIT braucht, deklariert das SDK selbst**, und das ist der Teil, der es lohnt,
zweimal gelesen zu werden, weil er gemessen und nicht angenommen ist: eine framework-abhängige
.NET-App unter der gehärteten Laufzeit **kann überhaupt nicht starten**. Die Bibliotheksvalidierung
weist Microsofts eigene `libhostfxr.dylib` ab, bevor eine Zeile deines Codes läuft, *„mapping process
and mapped file (non-platform) have different Team IDs“*, und die Laufzeit im Bundle mitzuliefern hilft
nicht, was die naheliegende Annahme und die falsche ist. Also fügt das SDK
`disable-library-validation` und `allow-jit` hinzu, wenn die Härtung an ist und die App nicht
vollständig AOT ist, protokolliert, was es hinzugefügt hat, und lässt dich nur deine eigenen
Bedürfnisse deklarieren.

`PhotonEntitlements` benennt die Schlüssel, die zählen, jeder sagt WANN du ihn brauchst, und
`Require(key)` nimmt jeden anderen: die Liste ist Apples und sie wächst. `EQ3004` weist einen zur
Laufzeit gebauten Schlüssel ab, denn Berechtigungen werden beim Build einsigniert.

**Wenn du wasmtime einbettest, ist der Schlüssel, den du deklarierst,
`RequireUnsignedExecutableMemory()`, nicht `RequireJit()`.** Die Namen täuschen: `allow-jit` deckt
Seiten ab, die auf Apples Weise gemappt sind (`MAP_JIT`), was .NETs eigener JIT verwendet, und darum
legt das SDK ihn schon für dich in ein gehärtetes, nicht-AOT-Bundle. wasmtime schreibt stattdessen
einfachen ausführbaren Speicher, also ist dieser eine Schlüssel die ganze Anforderung, und
`RequireJit()` daneben zu deklarieren ist eine harmlose Nulloperation. Was entscheidet, ist, wie die
Engine ihre Seiten mappt, nicht dass sie WebAssembly ausführt: eine andere WASM-Laufzeit mag durchaus
`MAP_JIT` verwenden, und dann hat das SDK es schon abgedeckt.

Mit einem echten Zertifikat gemessen, alle drei Zeilen: JIT allein wird beim ersten Gebrauch mit
SIGKILL beendet, mit `"namespace":"CODESIGNING"` und `"indicator":"Invalid Page"` im Absturzbericht;
JIT plus unsigned besteht; und unsigned ALLEIN besteht auch, und das hat bewiesen, dass die
JIT-Deklaration nie die Variable war. Unter `PublishAot` deklariert das SDK nichts für dich, also
findet eine AOT-App ihr eigenes Rezept: diese hat niemand gemessen.

Zu wissen wert, weil nichts ohne ein Signierzertifikat die gehärtete Laufzeit überhaupt beansprucht,
also übersteht dies eine vollständig grüne Suite und erscheint bei deiner ersten notarisierten
Veröffentlichung.

Drei Regeln halten die Signatur ehrlich:

- **Das Bundle ist die Nutzlast.** `Contents/MacOS` wird jedes Mal aus der Build-Ausgabe neu gebaut,
  nie angesammelt: eine Datei, die die Ausgabe nicht mehr erzeugt, bleibt nicht in der App zurück.
- **`runtimes/` ist eine Positivliste** (`osx*`, `unix*`). Nur RIDs, die ein macOS-Prozess laden kann,
  kommen hinein; ein Paket, das auch native Assets für `browser-wasm` oder `linux-x64` mitliefert
  (Microsoft.Data.Sqlite tut das), lässt `codesign --deep` nicht das ganze Bundle ablehnen.
- **Ein Signierfehler bricht den Build**, statt der App ihre vorige Signatur zu lassen: eine Identität,
  die zwischen Builds umschlägt, ist der Weg, auf dem eine Erlaubnis für vollen Festplattenzugriff
  still verdampft, denn TCC schlüsselt ihre Erlaubnisse auf die Signieridentität.

### Die App, die du ausliefern kannst, kommt aus `dotnet publish`

*Seit **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

Das Bundle landet IM Veröffentlichungsverzeichnis, neben den losen Dateien, dort, wo MAUI sein eigenes
hinlegt und daher dort, wo die Werkzeuge schon hinsehen, und jede Veröffentlichungsentscheidung
erreicht es: Trimmen, eigenständig, Einzeldatei, AOT. Nichts zu konfigurieren: `dotnet publish`
erzeugt es.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/My App.app
```

**Das Trimmen funktioniert.** Eine App benennt ihre Shell nie im Code, also verwurzelt das SDK, was es
hinzugefügt hat, annotiert die Nahtstellen, durch die der Container reicht, und schaltet den Generator
für die Konfigurationsbindung in der Assembly ein, die ihre Einstellungen bindet. Eine getrimmte App
wird ohne Trimm-Warnungen veröffentlicht.

### Native AOT: die Matrix, Zeile für Zeile

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="aot-windows" src=".github/workflows" -->

Eine Photon-App wird mit `PublishAot` zu einem nativen Image veröffentlicht, und die CI hält es. Das Projekt sagt eine
Zeile, und das SDK erledigt den Rest:

```xml
<PublishAot>true</PublishAot>
```

```bash
dotnet publish -c Release -r win-x64
```

Gehalten wird eine Matrix, eine Zeile je Plattform, die die Aussage abdeckt, und eine Zeile gibt es nur, wenn ein
CI-Job sie veröffentlicht, zählt und ausführt:

| Plattform | Shell | Backend | Trimming- und AOT-Warnungen | CI |
|---|---|---|---|---|
| Windows (`win-x64`) | Win32 | Vulkan, wo es einen Treiber gibt; das Reference-Backend, wo keiner da ist (der Runner hat keinen) | **0** `IL2xxx`/`IL3xxx` | `aot-windows` |

Die Zeile ist die Desktop-Beispiel-App (`samples/PhotonDesktop`: die Komponentengalerie, die Diagramme, die Tabelle mit
ihren Formeln, der Code-Editor), veröffentlicht mit demselben SDK, das die App eines Entwicklers nutzt. Der Job
schlägt bei einer Trimming- oder AOT-Warnung fehl, die die eingecheckte Baseline nicht enthält, und nennt ihren Code und
ihre Quelle; die Baseline darf nur schrumpfen und hat heute keinen Eintrag. Danach führt er das Image mit 120 Frames aus
und liest, was es ausgibt, nie nur den Exit-Code: Das Image hat 120 Frames über das Reference-Backend präsentiert, seine
124 Accessibility-Elemente über UI Automation aufgebaut und sich von selbst mit Code 0 beendet. Ein Prozess, der nie
gestartet ist oder nie gezeichnet hat, ist ein Fehlschlag.

**Noch nicht abgedeckt:** macOS (ein natives Image des Beispiels wird gebaut und zeichnet auf einem Mac, aber die CI
hält es nicht, und sein Entwicklungs-Bundle braucht unter `PublishAot` `UseAppHost`), iOS, Android und Linux (Photon hat
noch keine Linux-Shell). Jede ist eine eigene Zeile, und keine wird von dieser versprochen.

### Sagen, was das System über deine App liest

*Seit **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

Die Info.plist wird aus C# geschrieben, am selben Builder wie alles andere:

```csharp
builder.Bundle
       .Copyright("© 2026 Acme")
       .Category(AppCategory.Utilities)
       .MinimumSystemVersion("13.0")
       .Agent()                       // eine Menüleisten-App: keine Dock-Kachel (Apple nennt es LSUIElement)
       .UrlScheme("acme")             // acme://… öffnet diese App
       .Key("NSSomeNewAppleKey", "value");   // der Notausgang, weiterhin in C#
```

Eine Deklaration GEWINNT über den eigenen Wert des Frameworks für denselben Schlüssel, und kein
Schlüssel wird zweimal geschrieben. `Category` ist ein Enum statt `public.app-category.utilities`, denn
diese Zeichenkette ist einen Tippfehler davon entfernt, still ignoriert zu werden, und niemand sollte
sie nachsehen müssen.

Eine Sache, die das SDK ohne Rückfrage richtigstellt: Apples Version besteht aus einer bis drei ganzen
Zahlen, und eine .NET-Vorabversion nicht, also lehnt die Notarisierung ein Bundle ab, das sie trägt.
`0.2.0-preview.46` wird `0.2.0`, und der Build sagt es einmal.

### Was ein iPhone davon liest

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

Dieselben Fakten erreichen die Info.plist eines iPhones, auch die mit ihrem Namen deklarierten:
`builder.Bundle.Flag("ITSAppUsesNonExemptEncryption", false)` beantwortet die Frage, die Apple zur Verschlüsselung
einer App stellt. Was die App deklariert, gewinnt auch dort, über den Namen und die Version, die .NET for iOS von sich
aus schreibt.

Drei bleiben draußen, weil nur ein Mac sie liest: `Category`, `MinimumSystemVersion` und `Agent`. Der Compiler sagt es
an der Zeile selbst, mit der Warnung von .NET für eine API, mit der eine Plattform nichts anfängt (`CA1416`). Eine
`Program.cs`, die einem Mac und einem Telefon dient, deklariert sie für den Mac:

```csharp
builder.Bundle.UrlScheme("acme");
if (OperatingSystem.IsMacOS()) builder.Bundle.Agent().Key("CFBundleDisplayName", "Acme for Mac");
else builder.Bundle.Key("CFBundleDisplayName", "Acme");
```

Der Build liest dieses `if`, daher erhält das Manifest jedes Systems die Zeilen, die dort ausgeführt werden: Der Name des
Macs oben kommt nie auf das Telefon und der des Telefons nie auf den Mac. Er liest `!`, `&&`, `||` und `else`, aber kein
`return` vor dem Aufruf.

Drei Schlüssel kommen aus der Projektdatei und bleiben draußen, wenn sie mit ihrem Namen deklariert werden:
`CFBundleIdentifier` (`EqBundleId`), `MinimumOSVersion` (`SupportedOSPlatformVersion`) und `CFBundleExecutable`
(`AssemblyName`). Eine Zeile, die einen davon oder einen Schlüssel, den nur ein Mac liest, mit seinem Namen deklariert,
ist im Build eines iPhones eine Warnung ([`EQ3009`](Diagnostics-de)), die dieselbe Abfrage löst.

### Eine iPhone-App mit einer eigenen Info.plist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

Keine App braucht eine. Wo es eine gibt, etwa für ein Anmeldepaket, das sein eigenes Schema verlangt, zählt sie neben dem,
was die App in C# deklariert:

```csharp
builder.Bundle.UrlScheme("acme");          // acme:// opens the app, beside the scheme its file lists
builder.Workspace.OpensMail();             // asked about once, whichever side says it
```

- Die Schemas, auf die die App antwortet, die Schemas, nach denen sie fragt, und was das Gerät haben muss, vereinen die
  beider Seiten, jedes einmal.
- Die Ausrichtungen, die die Datei auflistet, ersetzen das Hochformat des SDK, denn eine solche Liste sagt, wohin sich die
  App nicht dreht.
- Ein Schlüssel mit einem einzigen Wert hat eine einzige Antwort: Ein in C# mit seinem Namen deklarierter Fakt gewinnt über
  den der Datei, und der Satz der Datei für eine Berechtigung gewinnt über den in C#.

Was das Teilmanifest eines Pakets auflistet, zählt auch. Füllt die Datei der App dieselbe Liste, behält .NET für iOS
standardmäßig nur die des Pakets, und was die App in C# angibt, kommt dort hinzu.

### Notarisierung und ein Datenträgerabbild

*Seit **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

Apple scannt die signierte App und stellt ein Ticket aus, ohne das eine heruntergeladene App mit
„kann nicht geöffnet werden, weil der Entwickler nicht verifiziert werden kann“ abgelehnt wird. Es sind
immer dieselben drei Schritte, also macht sie das SDK: so zippen, wie `notarytool` es erwartet,
einreichen und WARTEN, dann das Ticket in das Bundle klammern, damit es ganz ohne Netz verifiziert.

```xml
<EqSigningIdentity>Developer ID Application: Acme (TEAMID)</EqSigningIdentity>
<EqNotaryProfile>acme-notary</EqNotaryProfile>
<EqPackageFormat>Dmg</EqPackageFormat>
```

Zugangsdaten leben nie im Projekt: entweder ein `notarytool`-Schlüsselbundprofil oder
`EqNotaryAppleId` + `EqNotaryTeamId` + `EqNotaryPassword` aus den Geheimnissen einer
CI: ein Laptop hat einen Schlüsselbund und ein Build-Agent nicht. Jedes davon erreicht `notarytool`
als eigenes Argument, ohne dass eine Shell es liest, und der Build gibt die Befehlszeile, die das
Passwort trägt, nicht wieder (*Seit 0.2.0-preview.62*). Eine Diagnose oder ein Binärprotokoll hält
weiterhin die Parameter jeder Aufgabe fest, also ist das einer notarisierten Veröffentlichung keine
Datei zum Teilen. Das Datenträgerabbild wird aus dem GEKLAMMERTEN Bundle gebaut, also reist das Ticket
darin mit und die App verifiziert offline, sobald sie herausgezogen wird.

**Noch nicht von Ende zu Ende bewiesen.** Die Schritte laufen in Reihenfolge und scheitern laut an
Zugangsdaten, die nicht existieren, und kein Bundle ist hier tatsächlich von irgendwem notarisiert
worden: niemand hat bisher ein *Developer ID Application*-Zertifikat, und das ist, was die letzte
Zeile hiervon braucht, nicht mehr Code. Deutlich gesagt, weil eine Seite, die eine Funktion
beschreibt, die niemand ausgeführt hat, eine Seite ist, die das sagen sollte.

## Accessibility: der Semantikbaum

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PhotonAccessibility" src="src/eQuantic.UI.Native.Shell.iOS" -->

Photon zeichnet seine eigenen Pixel, also sieht das Betriebssystem eine opake Ansicht, und ohne einen
Semantikbaum ist die App für einen Screenreader UNSICHTBAR. Der Baum ist ein Bildartefakt erster
Klasse:

- **`SemanticsTree.Collect(frame)`** (gemeinsam, zielneutral) leitet Semantik in Leserichtung aus dem
  realisierten Layout ab, die Seite UND die Überlagerungsschichten beide, also werden Dialoge gesehen.
  Rollen: StaticText, Button, Link, TextField, CodeField, Slider (ein Adjustable), Image (beschriftetes
  Icon), Checkbox, Switch, GridCell, ProgressIndicator, Group, eine für jede drückbare Rolle, und die
  Tab-Leiste, die Radiogruppe, die Combobox und die Dialoge (beide unten). Der innere Text eines
  Steuerelements ist sein zugänglicher Name (die `<button>text</button>`-Regel des Webs); ein
  beschriftetes `Icon` meldet sich, ein unbeschriftetes ist Dekoration; `TextEntry.Label` benennt ein
  Feld. Die Identität ist die POSITION des Knotens, eine ganzzahlige Id, die sein Element vom
  Einhängen bis zum Aushängen behält (`SemanticNode.Id`), dieselbe Identität, die Drücke, Fokus und
  Scrollen verwenden, denn ein Neubau ersetzt die Knoten und Referenzen veralten. Ein Link in einem
  Absatz hat eine eigene Id, die die Position des Absatzes behält.
- **Aus dem Blick gescrollter Inhalt ist eingeschlossen**, genau wie bei `FocusStop` und absichtlich
  anders als bei den Trefferregionen des Zeigers: die lineare Navigation reicht unter den Falz; der
  Zuschnitt bewacht den Zeiger, nicht den Leser.
- **`PhotonHost.Semantics()`** legt den Baum offen; **`PhotonHost.Activate(id)`** führt ein
  Steuerelement so aus, wie eine Berührung es tut (aus den Regionen des aktuellen Bildes aufgelöst,
  deaktivierte abweisend); verstellbare Elemente antworten auf Erhöhungs- und Verringerungsaktionen
  über `Adjust(id, direction)`.
- **macOS-Brücke** (`PhotonAccessibility`): die Inhaltsansicht antwortet auf `accessibilityChildren`
  mit `EQAXElement`s (ein `NSAccessibilityElement`, das gedrückt werden kann): Rolle und Unterrolle,
  Beschriftung, Wert, aktiviert, y-gespiegeltes `accessibilityFrameInParentSpace`, die Id des Knotens
  als `accessibilityIdentifier`, und `accessibilityPerformPress` über `Activate` geroutet. Jeder Knoten
  behält EIN Element, solange er lebt, bei jeder Abfrage über das informiert, was der Knoten jetzt sagt,
  und erst freigegeben, wenn der Knoten den Baum verlässt, also stirbt das Element, auf dem VoiceOver
  steht, nie unter ihm weg. Die Inhaltsansicht ist selbst die `AXGroup`, die das Fenster listet, der Elternteil der Elemente. Ihr fokussiertes Element ist das des
  Knotens mit der Tastatur, und VoiceOver erfährt, wenn die Tastatur wandert
  (`NSAccessibilityFocusedUIElementChangedNotification`), sobald eine Assistenz-App den Baum gelesen hat.
- **iOS-Brücke** (`PhotonAccessibility`): die `PhotonView` ist ein Accessibility-CONTAINER, dessen
  Elemente aus dem Baum in Leserichtung gebaut werden: die Rolle auf `UIAccessibilityTrait`s abgebildet,
  die Rahmen in den Bildschirmraum umgerechnet, die Id des Knotens als `accessibilityIdentifier`, und
  der Doppeltipp und die Verstellwischbewegung als `accessibilityActivate` /
  `accessibilityIncrement` / `accessibilityDecrement` exportiert, über `Activate` und `Adjust`
  geroutet. Ein Häkchen ist
  ein Button, dessen WERT `"1"`/`"0"` ist, UIKits eigener Vertrag für einen Umschalter, und darum wird
  der Zustand in der Sprache des Nutzers gemeldet, ohne dass das Framework eines der beiden Wörter
  mitliefert. Das Ausklappen reitet auf iOS 17s `accessibilityExpandedStatus`. Die Elemente werden neu
  gebaut, wenn der Baum sich ÄNDERT, statt je Abfrage (VoiceOver fragt die Liste ab, während es sie
  abgeht), und `LayoutChanged` wird nur gesendet, während VoiceOver läuft.
- **Android-Brücke** (`PhotonAccessibility`, ein `AccessibilityNodeProvider`): die
  `PhotonSurfaceView` antwortet für eine VIRTUELLE Hierarchie: ein Kind je Semantikknoten, die Rolle
  als Klassenname der Plattform (`android.widget.Button`, `CheckBox`, `RadioButton`, `Switch`,
  `SeekBar`, `EditText`, `ImageView`, `TextView`), Grenzen in Bildschirmpixeln, `ACTION_CLICK` über
  `Activate`, Scrollen vor und zurück über `Adjust`, und das Erkunden durch Berührung aus
  `dispatchHoverEvent` beantwortet. Das Ausklappen ist dort eine AKTION statt eines Flags: Ausklappen
  anzubieten ist, wie ein Knoten sagt, dass er geschlossen ist. Die Ansicht muss sich als
  `IMPORTANT_FOR_ACCESSIBILITY_YES` deklarieren, da sie die einzige Ansicht im Fenster ist, und ohne
  das hat das Fenster überhaupt keine zugängliche Wurzel.
- **Windows-Brücke** (`UiaBridge`, UI Automation): das Fenster beantwortet `WM_GETOBJECT` mit einer
  Fragmentwurzel, und jeder Knoten ist ein eigenes Element darunter, das die Sprachausgabe (Narrator),
  NVDA und Inspect lesen (unten).
- **Zwei Grenzen, eine auf jedem Telefon**: keine Plattform hat einen dritten Häkchenzustand, also wird
  ein `mixed`-Häkchen ohne einen gemeldet, statt zu behaupten, es sei aus; und Android hat keine
  Link-Klasse, also wird ein Link als das gemeldet, was er tut.
- **Beweis**: `SemanticsTests` nageln Reihenfolge, Benennung, Sichtbarkeit von Dialogen, das
  Auftauchen Deaktivierter und die Aktivierungsaktion fest, dazu die PARITÄTSSCHRANKE
  `SemanticsMatchFocusStops`, die den Semantikgang und den Eingabegang davon abhält, je
  auseinanderzulaufen. Der Selbsttest jeder Shell fragt dann die PLATTFORM, nicht den Baum: das
  macOS-Fenster druckt seine lebenden `accessibilityChildren`, der iOS-Controller sendet die echten
  Objective-C-Selektoren, und unter Android liest `uiautomator dump` die App von außen über dieselbe
  Dienstkette, die TalkBack nutzt. Derselbe Bildschirm antwortet auf allen drei mit denselben 26
  Elementen.
  Unter Windows fragt `UiaClientTests` UI Automation selbst, aus einem anderen Apartment, was es in
  einem echten Fenster liest.
- Die Web-Parität ist dem Web-Realisierer eingeboren (echte `<button>`/`aria-label`/placeholder), also
  ist dort nichts geschuldet. Der Baum ist zielneutral und jede Shell hat ihre Brücke.

### Windows: UI Automation

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

Ein Photon-Fenster unter Windows wird über UI Automation gelesen, aus demselben Semantikbaum, den
VoiceOver und TalkBack lesen, und die App schreibt nichts dafür.

- **Ein Element je Knoten**, ein direktes Kind der Wurzel des Fensters in Lesereihenfolge, gefunden über
  die Id des Knotens (seine `AutomationId`), solange der Knoten lebt. Eine Position, die eine andere ART
  von Knoten aufnimmt, eine andere Rolle oder einen Zustand, der ihr ein anderes Muster gibt, ist ein
  anderes Element, wie auf dem Mac: ein Leser behält den Steuerelementtyp und die Muster, die er gelesen
  hat.
- **Der Steuerelementtyp** ist die Rolle in den Worten, die Chromiums Windows-Provider derselben
  ARIA-Rolle gibt (`NativeRole.Uia`): ein Feld ist ein `Edit`, ein Häkchen eine `CheckBox`, ein Schalter
  ein `Button`, ein Tab ein `TabItem` in einem `Tab`, ein Dialog ein `Window`, dessen `IsDialog` wahr
  ist, ein Raster ein `DataGrid` aus `DataItem`s, ein Teiler ein `Thumb`.
- **Die Muster folgen dem Zustand**, wie Chromium sie entscheidet, also bekommt ein Leser nie zwei Wege,
  dasselbe zu drücken: ein Häkchen oder ein Schalter ist `Toggle` und nie `Invoke` daneben; ein Radio
  und ein gewählter Tab, eine Option, eine Baumzeile oder eine Zelle sind `SelectionItem`; ein Knoten,
  der sich öffnet, ist `ExpandCollapse`; ein Feld und eine Combobox sind `Value`; ein Slider und ein
  Fortschrittsbalken sind `RangeValue`, schreibgeschützt, wo nichts ihn einstellt; eine Tabelle oder ein
  Raster ist `Grid` und seine Zellen `GridItem`; `Invoke` ist, was von einem drückbaren Element bleibt.
  Ein Tab trägt kein `Invoke`.
- **Die Eigenschaften**: die Beschriftung ist der Name, die Beschreibung der Hilfetext, eine Überschrift
  ihre Ebene, eine Live-Region ihre Live-Einstellung, eine Baumzeile ihre Ebene und ihr Platz, ein Wert,
  der seine Prüfung nicht besteht, `IsDataValidForForm` falsch, und das aktuelle Ziel `current=page` in
  seinen ARIA-Eigenschaften.
- **Handeln**: `Invoke`, `Toggle`, `Select`, `Expand` und `Collapse` führen den Knoten über `Activate`
  aus, wie es ein Druck tut; `RangeValue.SetValue` macht einen Schritt zum Wert hin über `Adjust`; und
  `SetFocus` landet auf einem Halt, ohne ihn zu drücken, in einem Feld, wo ein Leser tippt, wie eine
  Person tippt. Den Text eines Feldes über UI Automation zu setzen, wird noch nicht angeboten.
- **Was sich ändert, wird nach dem Bild gesagt, das es geändert hat**: die Tastatur, die sich bewegt, der
  neue Zustand jedes Musters und die Worte jeder Live-Region als Benachrichtigung, eine bestimmte als die
  wichtigste. Nichts wird ausgelöst, bevor ein Leser das Fenster erfragt hat, oder solange keiner
  zuhört, also zahlt ein Fenster, das niemand liest, nichts.
- **Ein Thread**: UI Automation ruft die Brücke auf dem eigenen Thread des Fensters auf, zwischen zwei
  seiner Nachrichten, also liest ein Leser nie ein halb gebautes Bild. Das braucht ein Single-Threaded
  Apartment, und das `Main`, das das SDK schreibt, deklariert eines (`[STAThread]`), wie jeder
  UI-Thread unter Windows. Ein Fenster, das auf einem Thread geöffnet wird, der keines ist, lässt UI
  Automation aus und druckt, warum.

#### Wo die Einfügemarke eines Felds steht

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

Ein Feld und eine Code-Surface werden auch über das `Text`-Muster von UI Automation gelesen: Narrator
hört, wo die Einfügemarke steht und was markiert ist, und liest das Zeichen, das Wort oder die Zeile, um
die sie sich bewegt hat, wie in jedem Windows-Eingabefeld ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)).

- Der Text des Felds ist sein Dokumentbereich. Seine Auswahl ist ein Bereich, der leere Bereich der
  Einfügemarke, wenn nichts markiert ist, und ein Feld, das niemand bearbeitet, hat keinen.
- Ein Bereich bewegt sich zeichenweise (ein ganzes Graphem, nie ein halbes Emoji), wortweise, zeilen-
  und absatzweise (an den Zeilenumbrüchen des Texts selbst) und dokumentweise.
- Der Text eines Passwortfelds sind auf jeder Shell die Punkte, die es zeichnet, einer für jedes Zeichen des
  Geheimnisses: Ein Screenreader erhält das Geheimnis nie, und die Einfügemarke zählt in den Punkten.
- Einen Bereich auszuwählen verschiebt die Auswahl des Felds, wie Ziehen über den Text es tut.
- Eine bewegte Einfügemarke löst `TextSelectionChanged` aus, ein geänderter Text `TextChanged`.
- Die Rechtecke eines Bereichs werden nicht gemeldet: Der Knoten weiß, wo das Feld ist, nicht, wo jedes
  Glyph steht.

#### Ein Passwortfeld

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

Ein `TextEntry` mit gesetztem `Obscure` gilt als Passwortfeld, wie das `type="password"` des Webs
([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)): Das `IsPassword` von UI Automation ist für ihn wahr, sodass Narrator es Passwort nennt und
das Getippte nicht wiederholt, und auf Android wird der Passwortzustand des Knotens gesetzt, den
TalkBack ebenso liest. Ein Feld, dessen Punkte gezeigt und wieder verborgen werden, sagt es dem
Screenreader, als dasselbe Element.

##### Auf dem Mac und unter iOS

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SecureTextFieldSubrole" src="src/eQuantic.UI.Native.Shell.MacOS" -->

Auf dem Mac ist ein solches Feld das sichere Textfeld von AppKit, die Unterrolle `AXSecureTextField`,
die `NSSecureTextField` und das `type="password"` von WebKit tragen, sodass VoiceOver es ein sicheres
Textfeld nennt und das Getippte nicht wiederholt. Ein Feld, dessen Punkte gezeigt werden, verliert die
Unterrolle, als dasselbe Element. iOS hat kein öffentliches Wort, mit dem das eigene
Bedienungshilfen-Element einer App es sagen könnte: Die Traits von UIKit nennen kein sicheres Feld, und
sein `secureTextEntry` wird von einer Texteingabe gelesen, die das Element des Feldes nicht ist. Dort
nennt VoiceOver es ein Textfeld und liest seinen Wert als die Punkte, die es zeichnet, nie das Geheimnis ([#2419](https://github.com/eQuantic/equantic-ui/issues/2419)).

### TalkBack hört die Einfügemarke und die Änderungen eines Felds

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FieldEdits" src="src/eQuantic.UI.Native.Components" -->

Auf Android sagt ein Feld TalkBack, was ihm Androids eigenes Eingabefeld sagt ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)): Der Knoten
sagt, wo die Einfügemarke und die Auswahl stehen, und ein Feld, in das man tippt, sagt, dass es
bearbeitbar ist, und dort bewegt TalkBack die Einfügemarke zeichen-, wort- und zeilenweise. Nach
jedem Frame meldet ein Feld, dessen Text sich geändert hat, wo die Änderung beginnt und wie viel
wegfiel und hinzukam, sodass TalkBack die getippten oder gelöschten Zeichen spricht, und ein Feld,
dessen Einfügemarke sich bewegt hat, meldet ihre zwei Enden, sodass TalkBack liest, worüber sie sich
bewegt hat. Eine Änderung wird nie als halbes Emoji gemeldet. Eine Code-Surface gibt dem
Screenreader die Zeilen um die Einfügemarke, ein Fenster, das sich verschiebt, wenn die Einfügemarke
die Zeile wechselt; dort gilt eine Änderung nur dann als Bearbeitung, wenn sie dort endet, wo die
Einfügemarke jetzt steht, wie beim Tippen, Löschen und Einfügen.

### Ein Screenreader folgt der Einfügemarke durch langen Code

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FieldReading" src="src/eQuantic.UI.Native.Components" -->

Ein Code-Editor beliebiger Länge wird auf Android und auf Windows gelesen wie die Editoren dieser
Systeme ([#2262](https://github.com/eQuantic/equantic-ui/issues/2262)):
TalkBack und Narrator lesen die Zeile, das Wort oder das Zeichen, worüber sich die Einfügemarke
bewegt hat, wo immer sie steht, und eine Bearbeitung fern der Einfügemarke, wie beim Ersetzen aller
Treffer, wird auch gemeldet.

- Beide bekommen den ganzen Text und nicht die Zeilen um die Einfügemarke, sodass ein Abschnitt, den ein
  Screenreader festhält, seinen Text behält, während sich die Einfügemarke bewegt. Unter Windows ist das,
  was das Feld als sichtbar nennt, die Zeilen um die Einfügemarke.
- Android bekommt bis zu 32.000 Zeichen eines Felds. Von einem längeren Text bekommt es den Teil um die
  Einfügemarke, und der Screenreader hört dieselben Bewegungen und Bearbeitungen.
- Eine Einfügemarke, die über einen eingeklappten Abschnitt geht, wird über die gezeichneten Zeilen
  gehört und nicht über das, was verborgen ist.
- Ein Screenreader, der auf dem Mac, unter iOS und im Web im Editor landet, hört die Zeilen um die
  Einfügemarke, zehn auf jeder Seite, und nicht die ganze Datei.
- Ein eigenes Modell hinter einer `CodeSurface` nennt seinen ganzen Text in `ReadWhole()`, neben den
  Zeilen seines `Reading`, und sagt dort, welche Abschnitte davon keine Zeile zeichnet.

### Jede drückbare Rolle, in den Worten jeder Plattform

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

Ein Radio, ein Tab, ein Menüpunkt, eine Option und ein Navigationsziel erreichen den Baum jeweils als
eigene Rolle, mit ihrem Zustand dort, wo das Web ihn hinlegt, und jede Brücke sagt es in den eigenen
Worten der Plattform.

| `PressableRole` | macOS (AppKit) | Android-Klasse | iOS (UIKit) | Windows (UI Automation) | Zustand |
|---|---|---|---|---|---|
| `Radio` | `AXRadioButton` | `RadioButton` | Button, ausgewählt wenn gewählt | `RadioButton` | checked, wie `aria-checked` |
| `Tab` | `AXRadioButton`, Unterrolle `AXTabButton` | `View` | Button | `TabItem` | selected, wie `aria-selected` |
| `MenuItem` | `AXMenuItem` | `MenuItem` | Button | `MenuItem` | keiner |
| `Option` | `AXMenuItem` | `View` | Button | `ListItem` | selected, wie `aria-selected` |
| `Destination` | `AXButton` | `Button` | Button | `Button` | current, wie `aria-current` |

Die Worte von AppKit, Android und UI Automation folgen dem Core-AAM des W3C für dieselbe ARIA-Rolle, und das ist, was
Safari und Chrome für die Web-Hälfte derselben Komponente offenlegen, mit zwei Abweichungen. Eine
Option ist `AXMenuItem`, das Wort für eine Wahl in macOS' eigenen Popups, wo Core-AAMs `AXStaticText`
sie als Absatz lesen würde. Ein Ziel behält auf allen drei die Worte eines Buttons, wie es das
`<button aria-current="page">` des Webs tut, denn ein `ListItem` ist nur ein Ziel, solange es die
aktuelle Zeile ist. Android hat keine Klasse für einen einzelnen Tab, eine Option oder einen Menüpunkt,
also liest TalkBack die Worte des Elements und seinen Zustand, so wie Androids eigene Menüs klingen.
UIKit hat für keine der fünf eine Rolle und sagt ein gewähltes Radio so, wie seine segmentierten
Steuerelemente es tun, mit dem Selected-Merkmal, statt mit der „1“ oder der „0“ eines Umschalters.

Wo sie gehört werden: die Punkte eines Menüs, die Optionen eines Select und eines Zeitauswählers, die
Ziele einer Navigationsleiste und einer Schiene, die aktuelle Zeile einer Liste, und die Tabs und
Radios eines `Tabs`, eines `RadioGroup` und eines `SegmentedControl`, jedes für sich innerhalb seiner
Gruppe gelesen (unten). Kein Element sagt noch, wo es in seinem Satz sitzt
([#502](https://github.com/eQuantic/equantic-ui/issues/502)).

### Tab-Leisten, Radiogruppen, Comboboxen und Dialoge

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TabBar" src="src/eQuantic.UI.Primitives" -->

Ein Tab-Streifen, eine Radiogruppe, das Feld eines Select und ein offener Dialog erreichen den Baum als
das, was sie sind, mit den Worten, die das Web ihnen gibt: `tablist`, `radiogroup`, `combobox`,
`dialog` und `alertdialog`.

| `SemanticRole` | macOS (AppKit) | Android-Klasse | iOS (UIKit) | Wo |
|---|---|---|---|---|
| `TabBar` | `AXTabGroup` | `TabWidget` | eine Gruppe | ein `Tabs`-Streifen |
| `RadioGroup` | `AXRadioGroup` | `RadioGroup` | eine Gruppe | ein `RadioGroup`, ein `SegmentedControl` |
| `ComboBox` | `AXPopUpButton` | `Spinner` | Button, ausgeklappt oder eingeklappt | das Feld eines `Select`, das eines `TimePicker` |
| `EditableComboBox` | `AXComboBox` | `EditText` | Textfeld, ausgeklappt oder eingeklappt | ein Textfeld, an dem eine Listbox hängt: das Gehe-zu-Feld des Code-Editors |
| `Dialog` | `AXGroup`, Unterrolle `AXApplicationDialog` | `Dialog` | eine Gruppe | ein offenes modales `Overlay`, der Kalender eines `DatePicker` |
| `AlertDialog` | `AXGroup`, Unterrolle `AXApplicationAlertDialog` | `AlertDialog` | eine Gruppe | ein `Dialog`, dessen Aktion zerstörend ist |

- **Eine Tab-Leiste und eine Radiogruppe sind Container.** Ein Leser landet auf der Leiste oder auf der
  Gruppe, hört ihren Namen, wenn der Autor einen gegeben hat (die Beschriftung eines `RadioGroup`), und
  dann jeden Tab oder jedes Radio der Reihe nach, mit dem, ob es gewählt oder angehakt ist; eines zu
  aktivieren führt den Handler aus, den eine Berührung ausführt. Die Tastatur bleibt unberührt: die
  Leiste ist ein Tab-Halt, und ihre Pfeile verschieben die Wahl. Die Gruppe
  selbst nimmt auf keiner Plattform eine Verstellgeste, wie macOS' Tab-Gruppen und Androids
  Radiogruppen keine nehmen.
- **Die Combobox ist das Feld, aus dem eine Liste öffnet**: das Drückbare, an dem ein Listbox-Panel
  hängt, wie im Web, und das sagt, ob seine Liste offen ist. Der Auslöser eines Menüs bleibt ein Button.
  Das Feld eines Selects und das eines Zeitauswählers sind nur zur Auswahl, also nehmen sie die eigenen
  Worte jeder Plattform für eine Aufklappliste, NSPopUpButtons `AXPopUpButton` und Androids `Spinner`, den
  TalkBack eine „Dropdown-Liste“ nennt. Ein Textfeld, an dem eine Listbox hängt, nimmt die der
  editierbaren Combobox, weiter unten.
- **Ein Dialog ist eine offene modale Schicht**, nach seiner Beschriftung benannt; eine zerstörende
  Bestätigung ist ein Warndialog. AppKit selbst beschreibt die `AXGroup` des Dialogs als „group“, also
  ist die Unterrolle das, was ihn als Dialog markiert. Die Schicht, die ein offenes Menü, ein Select
  oder ein Tooltip auf Photon öffnet, ist kein Dialog und kein Halt: das Web hat dort keine Schicht.
  Der Kalender eines Datumsauswählers ist ein Dialog, wie er es im Web ist.
- **UIKit hat für keinen der vier Container ein Merkmal.** Es sagt eine Tab-Leiste und eine modale
  Ansicht mit einer Eigenschaft eines CONTAINERS, der selbst kein Element ist, den die iOS-Brücke nicht
  baut, also hört es sie als Gruppe, die den Namen trägt.

#### Ein Textfeld, aus dem sich eine Liste öffnet

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

Ein Textfeld, an dem eine Listbox hängt, ist eine **editierbare Combobox**, und das Gehe-zu-Feld des Code-Editors ist eine. Es ist nach
seiner Beschriftung benannt, hat seinen Text als Wert und sagt, ob seine Liste offen ist, in den Worten von
Core-AAM für eine Combobox, in die eine Person tippt: NSComboBoxs `AXComboBox`, die VoiceOver „Combobox“
nennt, und Androids `EditText`. Die Option, auf der die Tastatur steht, wird vom Feld aus angesagt, während
sie wandert, wie ein Web-Leser dem `aria-activedescendant` des Feldes folgt, und erneut, wenn die Liste
öffnet. VoiceOver hört sie, auf macOS und auf iOS. TalkBack noch nicht: Android liest eine Änderung nur vom
Knoten einer Live-Region, und der Knoten des Feldes trägt seinen eigenen Text.

## Stand

Die native Suite nagelt das Verhalten der Engine mit **120 committeten Golden-Bildern** fest
(Komponentenpaare hell+dunkel, Blattzustände mitten im Ziehen, Texturdeckung) neben den Unit- und
Host-Suiten. Das Fenster betreibt den Write-once-Showroom mit echtem Text, echten Icons, echten Menüs
und echten Gesten auf den macOS-, iOS- und Android-Shells. Aktuelle Umfangsgrenze: die Android-Shell
dekodiert noch keine Bilder, dort rendert `Image` also seine Platzhalteroberfläche.
