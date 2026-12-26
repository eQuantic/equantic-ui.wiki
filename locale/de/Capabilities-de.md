# Gerätefähigkeiten

> 🌐 Diese Seite auf: [English](Capabilities) · [Português](Capabilities-pt-BR) · [Español](Capabilities-es) · [Français](Capabilities-fr) · **Deutsch**

Was die Maschine kann (Kamera, Standort, Fotos, Biometrie, das Netzwerk) als **Dienste, die per
Konstruktor genommen werden**, je Host realisiert. Eine Komponente fragt nach einer Fähigkeit und
erfährt nie, welches Ziel geantwortet hat.

```csharp
public sealed class ScanShell(ICamera? camera, ILocation? location) : StatefulComponent
{
    private async void LocateAsync()
    {
        if (location is null) return;             // dieser Host hat keinen
        var here = await location.GetCurrentAsync();
    }
}
```

**Nullable, immer.** Ein Host, der etwas nicht kann, registriert nichts, der Dienst löst also zu
`null` auf, und die Anwendung zeigt, was sie ohnehin schon zu zeigen weiß. Das ist überall die
Antwort des Frameworks: das Fehlen melden, statt mit einem Stub so zu tun, der später scheitert, in
einem schlechteren Moment.

| Fähigkeit | Was sie beantwortet | Seit |
|---|---|---|
| `IPhotoLibrary` | `GetPermissionAsync()`, `PickImageAsync()`, ein Bild, das die Person gewählt hat | 0.2.0-preview.1 |
| `ICamera` | `StartPreviewAsync()` für eine `ICameraSession`: eine Live-Textur, und deren `Capture()` für ein Standbild | 0.2.0-preview.1 |
| `ILocation` | `GetCurrentAsync()`, und `Subscribe(…)` für den Strom der Änderungen | 0.2.0-preview.1 |
| `IBiometrics` | `IsAvailable`, `AuthenticateAsync(reason)`: Face ID / Touch ID / das Eigene der Plattform | 0.2.0-preview.1 |
| `IMotionSensor` | `Subscribe(…)` für Bewegungsmesswerte des Geräts | 0.2.0-preview.1 |
| `INetworkStatus` | `Current`, und `Subscribe(…)`: Erreichbarkeit und was sie trägt | 0.2.0-preview.1 |
| `ITextClipboard` | `ReadAsync()` / `Write(text)`, für den eigenen Kopieren-Button einer Seite und das, worüber ein natives Feld kopiert, ausschneidet und einfügt. Jedes Ziel, die Telefone eingeschlossen | 0.2.0-preview.1 |
| `IThemeController` | Der Hell/Dunkel-Schalter. Siehe [ServerIntegration](ServerIntegration-de) | 0.2.0-preview.1 |
| `IAppStorage` / `ISecretStore` | Dauerhafte Einstellungen und Geheimnisse. Siehe [Speicher](Storage-de) | **0.2.0-preview.10** |
| `IClock` | `Every(interval, onTick)`: die Zeit selbst, als etwas, das eine Komponente abonnieren kann | **0.2.0-preview.31** |
| `IFrameTicker` | `OnFrame(tick)`: ein Callback vor jedem Frame, mit dessen Zeit und dem Delta, für das, was ein Stil nicht ausdrücken kann | **0.2.0-preview.46** |
| `IUiDispatcher` | `IsOnUiThread`, `Post(work)`: der Thread, von dem aus eine UI berührt werden darf, und der Weg dorthin | **0.2.0-preview.46** |
| `IConsent` | `State`, `Grant()`, `Deny()`: die Antwort der Besucherin auf nicht notwendiges Tracking, der Cookie, von dem der GTM-Installer abhängt. Siehe [Analytics](Analytics-de) | **0.2.0-preview.46** |
| `IDeepLinks` | `Launch`, `Subscribe(onOpened)`: die URLs, MIT denen diese Anwendung geöffnet wird. Photon | **0.2.0-preview.47** |
| `IFileDialogs` | `PickFile`, `PickFiles`, `PickFolder`, `PickSavePath`: eine PERSON nach einer Datei fragen. Desktop | **0.2.0-preview.47** |
| `IWorkspace` | `Reveal(path)`, `OpenFile(path)`: eine DATEI dem System übergeben. Desktop | **0.2.0-preview.49** |
| `IUrlLauncher` | `OpenUrlAsync(url)`, `CanOpen(url)`: einen LINK dem System übergeben, nach den Schemata, die die Anwendung öffnet. Photon, die Telefone eingeschlossen | **0.2.0-preview.64** |
| `IServerEvents` | `Subscribe(topic, onEvent, onRefused)`, `Connection`, `OnConnectionChanged(…)`: was der Server auf einem typisierten Topic veröffentlicht, über eine Verbindung je Seite. Web. Siehe [Server-Events](ServerEvents-de) | **0.2.0-preview.61** |
| `IPasskeys` | `IsAvailable`, `CreateAsync(options)`, `AuthenticateAsync(options)`: ein Passkey, erstellt und benutzt mit dem Web-Authentication-JSON der Relying Party. Web. Siehe [Passkeys](#passkeys) | **0.2.0-preview.65** |
| `IFilePicker` | `IsAvailable`, `PickFileAsync(filters)`, `PickFilesAsync(filters)`: eine PERSON um Dateien zum Lesen oder Senden bitten, beantwortet als `PickedFile`. Web und Windows. Siehe [Dateien auswählen](#dateien-auswählen) | **0.2.0-preview.66** |
| `IFileSaver` | `IsAvailable`, `SaveTextAsync(name, text)`, `SaveBytesAsync(name, content)`: einer PERSON eine Datei anbieten, die die Seite erstellt hat, zum Behalten. Web und Desktop. Siehe [Eine Datei speichern, die die Seite erstellt hat](#eine-datei-speichern-die-die-seite-erstellt-hat) | **0.2.0-preview.68** |
| `IUploads` | `IsAvailable`, `Start(file, policy)`: ein `PickedFile` unter einer `UploadPolicy` an den eigenen Server der App senden, beantwortet als `Upload` zum Verfolgen, Pausieren oder Abbrechen. Web. Siehe [Uploads](Uploads-de) | **0.2.0-preview.66** |
| `IFrameHost` | `IsFramed`, `Post(kind, data)`, `Subscribe(onMessage)`: die Seite, die diese einbettet, gehört und benachrichtigt nur von den Ursprüngen, die die App erlaubt und die allein die Seiten der App einbetten dürfen, mit oder ohne Content-Security-Policy (`http` außerhalb von Development nur auf dem Loopback). Web. Siehe [Komponenten](Components-de) | **0.2.0-preview.76** |
| `IAppLifecycle` | `Current`, `Subscribe(onChanged)`: ob die Anwendung im Vordergrund, sichtbar, nicht sichtbar oder angehalten ist. Alle Ziele. Siehe [Wenn die Anwendung aus dem Blick gerät](#wenn-die-anwendung-aus-dem-blick-gerät) | **0.3.0-preview.1** |
| `IMaps` | `IsAvailable`, `SearchAsync(query)`, `ShowAsync(latitude, longitude, label)`: ein Ort, in der Karte der Person geöffnet, den Link setzt jede Shell zusammen. Photon. Siehe [Ein Ort auf der Karte der Person](#ein-ort-auf-der-karte-der-person) | **0.3.0-preview.2** |

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="interface IClock" src="src/eQuantic.UI.Primitives" -->

### Der Thread, von dem aus eine UI berührt werden darf

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IUiDispatcher" src="src/eQuantic.UI.Primitives" -->

Ein Bildschirm wird auf EINEM Thread gebaut, ausgelegt und gezeichnet: dem Haupt-Thread der
Plattform auf jedem nativen Ziel, und dem einzigen Thread, den es in einem Browser gibt. Alles
andere, was eine Anwendung tut, passiert anderswo: ein Scanner, der eine Platte durchläuft, ein
Download, ein Lesevorgang in einer Datenbank. Wenn eines davon fertig ist, will es zeigen, was es
gefunden hat, und `SetState` ist der Weg.

Felder einer Komponente, die von einem anderen Thread aus geändert werden, während der
Render-Thread genau diesen Baum liest, sind ein Data Race ohne Fehlermeldung: ein Frame, gezeichnet
aus halb altem Zustand, eine Sammlung, die aufgezählt wird, während sie wächst, ein Absturz, der
sich einmal pro Woche reproduziert.

**Nichts, was einzuschalten wäre.** `SetState` fragt zuerst `IUiDispatcher`. Abseits des UI-Threads
wird die ganze Änderung eingereiht und läuft am Anfang des nächsten Frames, bevor irgendetwas gebaut
wird; auf ihm läuft sie inline. Wo es keinen anderen Thread gibt, gibt es nichts zu
marshallen, und die ehrliche Antwort ist, dass die Fähigkeit sich als bereits auf dem UI-Thread
meldet: Der Browser hat einen Thread, und ein Server rendert eine Anfrage auf dem Thread, der
gefragt hat.

**Und die Linie, die er nicht überschreitet.** Der Dispatcher macht den Zustand sicher, der durch
`SetState` reist. Geteilter Zustand, den ein Worker-Thread AUSSERHALB davon berührt, bleibt Sache
der Anwendung: ein Modell, das die Anwendung auf einem Hintergrund-Thread stutzt, eine Sammlung, an
die ein Task anhängt. Eine Anwendung, die diese Fähigkeit als "Threading ist jetzt erledigt" läse
und ihre eigene Absicherung löschte, würde das Einzige löschen, was zwischen dem Render-Durchgang
und einem Baum steht, der unter ihm verändert wird. Was der Dispatcher dieser Absicherung gibt, ist
eine Garantie, die sich lohnt: Das `SetState`, das ein Flag SETZT, läuft inline, wenn es vom
UI-Thread kommt, das Flag ist also schon oben, bevor die Arbeit beginnt.

### Die Frame-Uhr

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IFrameTicker" src="src/eQuantic.UI.Primitives" -->

`IClock` ist bewusst periodisch (Hunderte von Millisekunden und mehr), und ihr eigener Zaun sagt,
warum Animation pro Frame darüber nicht angeboten wurde. `IFrameTicker` ist dieser andere Kontrakt:
ein Callback vor jedem Frame, der die Zeit des Frames und das Delta seit dem letzten des Abonnenten
trägt, auf dem UI-Thread und bevor der Baum gebaut wird, sodass ein `SetState` in einem Tick das
ist, was genau dieser Frame zeichnet.

```csharp
protected override void OnMount() =>
    _ticking = Ticker.OnFrame(tick => SetState(() => _phase += tick.DeltaMs / 1000f));

protected override void OnUnmount() => _ticking?.Dispose();
```

Ein Abonnement HÄLT DIE FRAMES AM LAUFEN, was der Zweck ist und auch der Preis: Geben Sie es frei,
wenn die Bewegung aufhört. Auf einem Server gibt es keine Frames, das Abonnieren gelingt also und
feuert nie.

**Die meiste Bewegung braucht nichts davon.** Eine Stiländerung gleitet von selbst (siehe
[Photon](Photon-de#bewegung-die-meint-was-sie-sagt)); der Ticker ist für das, was ein Stil nicht
ausdrücken kann: Physik, eine Simulation, Geometrie, die in jedem Frame aus Daten neu berechnet
wird, die nie stillstehen.

#### Die Zeit eines Ticks

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct FrameTick(double TimeMs" src="src/eQuantic.UI.Primitives" -->

`tick.TimeMs` ist die Frame-Uhr des Hosts, ein `double` in Millisekunden, nach Tagen so genau wie in der ersten Minute.
Jeder Host startet sie zu einem eigenen Zeitpunkt, eine Komponente liest also die Differenz zweier Ticks: Behalten Sie
die Zeit als `double` und verengen Sie die Differenz.

### Wenn die Anwendung aus dem Blick gerät

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface IAppLifecycle" src="src/eQuantic.UI.Primitives" -->

`IAppLifecycle` sagt, wo die Anwendung für die Person steht, die sie benutzt, und jede Änderung
davon. Sein `Current` ist ein `AppLifecycleState`, die fünf Zustände von Flutters
`WidgetsBindingObserver`, in Flutters Reihenfolge:

- `Resumed`: sichtbar, im Vordergrund und nimmt Eingaben an.
- `Inactive`: sichtbar, ohne den Fokus. Ein anderes Fenster hat ihn, oder eine Abfrage liegt über
  der Anwendung.
- `Hidden`: nicht sichtbar. Das Fenster ist minimiert oder der Tab im Hintergrund.
- `Paused`: im Hintergrund angehalten, wo ein Telefon den Prozess ohne weiteres Wort beenden kann.
- `Detached`: gar keine Ansicht, bevor die erste erscheint und nachdem die letzte geschlossen ist.

Eine Änderung durchläuft jeden Zustand zwischen dem, wo die Anwendung war, und dem, wo sie ist: Ein
Fenster, das minimiert wird, während es den Fokus hatte, wird als `Inactive`, dann `Hidden` gehört
und kommt als `Inactive`, dann `Resumed` zurück. Eine Komponente handelt also auf dem einen Zustand,
der sie angeht. Eine Uhr, die niemand sieht, hält bei `Hidden` an und läuft wieder, sobald die
Anwendung sichtbar ist:

```csharp
public sealed class LiveCounter(IClock clock, IAppLifecycle lifecycle) : StatefulComponent
{
    private IDisposable? _tick;
    private IDisposable? _watch;
    private int _seconds;

    protected override void OnMount()
    {
        _watch = lifecycle.Subscribe(state =>
        {
            if (state == AppLifecycleState.Hidden) Stop();
            else if (InView(state) && _tick is null) Start();
        });
        if (InView(lifecycle.Current)) Start();
    }

    protected override void OnUnmount()
    {
        _watch?.Dispose();
        Stop();
    }

    private static bool InView(AppLifecycleState state) =>
        state is AppLifecycleState.Resumed or AppLifecycleState.Inactive;

    private void Start() => _tick = clock.Every(TimeSpan.FromSeconds(1), () => SetState(() => _seconds++));

    private void Stop()
    {
        _tick?.Dispose();
        _tick = null;
    }

    public override VisualNode Build(ComponentContext context) => Text($"{_seconds}s in view");
}
```

Jedes Ziel liest den Zustand aus seinen eigenen Fakten. Das Web liest die Sichtbarkeit der Seite,
den Fokus des Fensters, die eingefrorene oder im Back-Forward-Cache gehaltene Seite und ihr
Entladen. Windows liest das Fenster, das angezeigt, minimiert, aktiviert und zerstört wird. Android
liest die Activity, die gestartet, fortgesetzt, pausiert, gestoppt und zerstört wird. Das Rendern
auf dem Server antwortet `Resumed` und hört nichts, denn das Markup wird gerendert, um gesehen zu
werden.

Ein Schritt über Flutter hinaus: Eine Anwendung, die außer Sicht startet, betritt den Zustand, in dem
sie ist. Flutter steigt von `detached` auf und sagt zuerst `resumed`, und eine Komponente, die ihre
Arbeit bei `resumed` beginnt, würde sie für einen Bildschirm beginnen, den niemand gesehen hat.

Der Bildschirm `/clock` des Dashboard-Beispiels zählt nur die Sekunden, in denen die Seite sichtbar
war.

### Der Mac und das iPhone melden ihn auch

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class AppleSceneLifecycle" src="src/eQuantic.UI.Native.Shell.Apple" -->

Nichts zu schreiben: auf einem Mac und auf einem iPhone löst sich `IAppLifecycle` auf wie überall
sonst, und der `LiveCounter` oben hält seine Uhr unter einem minimierten Fenster und im Hintergrund
eines Telefons an. Jede Shell liest, was ihre Plattform sagt.

**Auf dem Mac** werden vier Tatsachen zusammen gelesen: die Anwendung aktiv oder nicht, ausgeblendet
(⌘H) oder nicht, das Fenster minimiert oder nicht, und das Fenster von einem anderen verdeckt oder
nicht. Das Fenster ist `Hidden`, solange es minimiert, die Anwendung ausgeblendet oder das Fenster
verdeckt ist, auch bei aktiver Anwendung, denn eine Uhr, die niemand sieht, soll anhalten. Es ist
`Resumed`, solange die Anwendung aktiv und das Fenster sichtbar ist, und `Inactive`, wenn es sichtbar
ist, aber ohne den Fokus: eine andere Anwendung im Vordergrund, oder daneben. Das Fenster zu schließen
oder zu beenden ist `Detached`, und danach wird nichts mehr gesagt.

**Auf dem iPhone** die Callbacks der Szene. Eine Szene, die aktiv wird, ist `Resumed`. Eine, die den
Fokus gleich verliert (ein Anruf, der App-Umschalter, der Weg zum Home-Bildschirm), ist `Inactive`, eine,
die in den Hintergrund geht, ist `Paused`, zu hören über `Hidden`, und eine, die zurückkommt, ist
`Inactive`, bis sie wieder aktiv ist. Auf den Home-Bildschirm geschickt und wieder geöffnet, wird die App
als `Inactive`, `Hidden`, `Paused` gehört, dann als `Hidden`, `Inactive`, `Resumed`. Das System kann eine
Szene im Hintergrund beenden und eine andere verbinden, wenn die Person zurückkehrt, und nur die neueste
Szene spricht: das Ende der alten wird nie als die Anwendung gehört, die unter einem Bildschirm im
Vordergrund anhält.

### Ein Link in die Anwendung

*Seit **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IDeepLinks" src="src/eQuantic.UI.Primitives" -->

Das `acme://activate?key=…` einer Lizenz-E-Mail, ein Link zurück von einer Anmeldung im Browser,
eine Kollegin, die einen Link auf einen Bildschirm einfügt. Das Schema zu deklarieren ist
`builder.Bundle.UrlScheme("acme")` (siehe
[Photon](Photon-de#sagen-was-das-system-über-deine-app-liest)); `IDeepLinks` ist die Anwendung,
die LIEST, womit sie geöffnet wurde. Ohne beide Hälften öffnet ein Deep Link die Anwendung an ihrer
Haustür und lässt fallen, was er trug, was für die Person, die geklickt hat, genau wie ein kaputter
Link aussieht.

```csharp
protected override void OnMount()
{
    if (Links.Launch is { } opened) Activate(opened);   // was diese Anwendung GESTARTET hat
    _link = Links.Subscribe(Activate);                  // und jeder von jetzt an
}

protected override void OnUnmount() => _link?.Dispose();
```

**Tun Sie beides, und hier ist der Grund.** `Launch` ist auf macOS in einem Konstruktor nicht
lesbar, gemessen statt angenommen. Die Start-URL kommt als AppleEvent an, AppleEvents werden VON der
Run Loop zugestellt, und die Run Loop startet, nachdem der erste Baum gebaut ist, ein Kaltstart
erreicht also einen ABONNENTEN und findet die Eigenschaft einen Moment früher noch null. Das
Abonnement ist, was einen Kaltstart auffängt; die Eigenschaft ist dafür da, später zu fragen, auf
einem Bildschirm, der danach gebaut wurde. Eine Anwendung, die beides tut, liegt überall richtig.

`Launch` wird einem Abonnenten nicht erneut zugestellt, eine Anwendung, die beides tut, handelt also
einmal. Eine URL, die die Anwendung nicht ERKENNT, wird trotzdem zugestellt: Zu entscheiden, was ein
unbekannter Host bedeutet, ist Sache der Anwendung, und sie zu verschlucken hieße, an ihrer Stelle
zu entscheiden und keine Spur zu hinterlassen. Ein String, der keine URL ist, wird verworfen.

**Auf einem Telefon** (*Seit 0.2.0-preview.63*) funktionieren dieselben zwei Zeilen, und dasselbe
`builder.Bundle.UrlScheme("acme")` ist die ganze Deklaration: Der Build schreibt den URL-Typ, den
ein iPhone liest, und den Link-Filter, den Android abgleicht, und niemand öffnet eine `Info.plist`
oder ein Manifest.

- Ein Telefon übergibt den Link MIT dem Start, dort ist `Launch` also schon gesetzt, wenn der erste
  Baum gebaut wird, und es ist exakt: Eine über ihr Icon geöffnete Anwendung antwortet `null`, und
  ein Link, der eine Stunde später angetippt wird, wird von einem Abonnenten gehört und wird nicht
  zu diesem Wert.
- Ein Link, der geöffnet wird, während die Anwendung läuft, erreicht die laufende Anwendung. Auf
  Android ist eine Anwendung, die ein Schema deklariert, ein einzelner Task, das System übergibt ihr
  den Link also, statt eine zweite Kopie darüber zu starten, und nur ein Link auf einem Schema, das
  die Anwendung deklariert hat, wird zugestellt, wer immer ihn geschickt hat.
- Das sind die eigenen Schemata der Anwendung. Ein `https`-Link, der die Anwendung ohne Rückfrage
  öffnet (Universal Links, App Links), braucht auch das Wort der Website und ist
  [noch nicht da](https://github.com/eQuantic/equantic-ui/issues/873).

Nur Photon: Im Web ist ein Deep Link die Adressleiste, und die gehört schon dem Router.

### Dateien auswählen

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IFilePicker" src="src/eQuantic.UI.Primitives" -->

`IFilePicker` bittet eine Person um Dateien zum Lesen oder Senden, und ein `DropTarget` nimmt die
auf, die auf einer Fläche abgelegt werden. Beide antworten mit `PickedFile`: einem Namen, einem
MIME-Typ, einer Größe und dem Inhalt, **nie einem Pfad**. Ein Browser gibt einer Seite den Inhalt
und nicht den Ort, an dem er liegt, und die Auswahl eines Telefons antwortet mit einer begrenzt
gültigen Adresse, also ist ein Pfad ein Versprechen, das nur ein Desktop halten kann. Wenn der Pfad
das Ziel IST, ein Dokument zum Bearbeiten an Ort und Stelle öffnen, ist das
[`IFileDialogs`](#eine-person-nach-einer-datei-fragen) des Desktops die Tür.

```csharp
public sealed class ImportCard(IFilePicker? picker) : StatefulComponent
{
    private static readonly FileFilter[] Sheets = [new FileFilter("Spreadsheets", "csv")];
    private bool _over;
    private string _status = "Nothing imported yet";

    public override VisualNode Build(ComponentContext context) =>
        DropTarget(
            Column(gap: Space.S3, children: [
                Text(_over ? "Release to import" : _status, TypeRole.BodyM),
                Button("Choose a file", onPressed: Choose),
            ]),
            onDropped: files => _ = Import(files[0]),
            onDragOverChanged: over => SetState(() => _over = over));

    private async void Choose()
    {
        if (picker is not null && await picker.PickFileAsync(Sheets) is { } file)
            await Import(file);
    }

    private async Task Import(PickedFile file)
    {
        var text = await file.ReadAllTextAsync();
        SetState(() => _status = $"{file.Name}: {text.Split('\n').Length} rows");
    }
}
```

Fragen Sie aus einem Druck-Handler. Ein Browser öffnet seine Auswahl nur als Antwort auf eine Geste
der Person, daher wird ein Aufruf aus einem Timer oder nach dem Warten auf etwas anderes abgelehnt,
und die Antwort ist dieselbe wie bei einem Abbruch: `null` von `PickFileAsync`, eine leere Liste von
`PickFilesAsync`.

Die Filter sind das, was die Auswahl zuerst anbietet, und ein Browser lässt die Person sie
erweitern, also prüfen Sie dort, wo es empfangen wird, was ankommt. Eine Datei auszuwählen liest
nichts von ihr: `ReadAllBytesAsync` und `ReadAllTextAsync` (UTF-8) lesen den ganzen Inhalt, was für
eine Datei gedacht ist, die klein genug ist, um sie ganz zu halten, eine Tabelle zum Importieren
oder ein Bild zur Vorschau.

Ein `DropTarget` ist für das Layout transparent: Das Kind ist die Fläche und zeichnet alles, und
`onDragOverChanged` meldet, wann Dateien darüber gezogen werden, damit die Fläche zum Ablegen
einladen kann. Nur Dateien zählen, und eine deaktivierte Fläche (`enabled: false`) lehnt das Ablegen
ab, statt es auf das durchfallen zu lassen, was dahinter liegt. Sobald eine Seite eine Ablagefläche
gezeigt hat, wird eine Datei, die außerhalb jeder Fläche losgelassen wird, abgelehnt, statt über der
Seite geöffnet zu werden. Ablegen ist eine Geste des Zeigers, also behalten Sie einen Button neben
der Fläche: Ihn erreichen eine Tastatur und ein Screenreader.

Um das Gewählte in fortsetzbaren Teilen an den eigenen Server der App zu senden, siehe
[Uploads](Uploads-de): Die Komponente `FileUpload` ist Fläche, Button und Fortschritt in einem.

Web und Windows (*Seit 0.2.0-preview.80*). macOS folgt in [#1216](https://github.com/eQuantic/equantic-ui/issues/1216) und die Telefone in
[#782](https://github.com/eQuantic/equantic-ui/issues/782): Bis dahin löst sich die Auswahl dort zu `null` auf, und eine Ablagefläche zeichnet
ihr Kind und nimmt nichts auf.

### Eine Datei speichern, die die Seite erstellt hat

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="interface IFileSaver" src="src/eQuantic.UI.Primitives" -->

`IFileSaver` ist die andere Richtung: eine Datei, die die Seite ERSTELLT hat, der Person zum Behalten
übergeben. Wiederherstellungscodes, die einmal gezeigt werden, ein aus einer Tabelle exportierter
Bericht, eine Zeichnung: Der Inhalt existiert nur in der Seite, also könnte ihn danach keine Adresse
ausliefern. Die Seite gibt einen Namen und den Inhalt, als Text oder als Bytes, und jedes Ziel tut,
was Speichern dort bedeutet.

```csharp
public sealed class RecoveryCodes(IFileSaver? saver, ITextClipboard? clipboard) : StatefulComponent
{
    private const string Codes = "7KQ2-M9XD\nP4TN-8WCE\nH6JB-2RZF\n";
    private string _said = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text(Codes, TypeRole.BodyL),
            Row(gap: Space.S3, children: [
                Button("Download .txt", onPressed: () => _ = Download()),
                Button("Copy all", Variant.Outline, onPressed: () => clipboard?.Write(Codes)),
            ]),
            Text(_said, TypeRole.BodyM),
        ]);

    private async Task Download()
    {
        if (saver is null) return;
        var outcome = await saver.SaveTextAsync("recovery-codes.txt", Codes);
        SetState(() => _said = outcome == FileSaveOutcome.Cancelled ? "Nothing was saved." : "Saved.");
    }
}
```

- **Der Browser** lädt sie herunter: Der Inhalt wird eine Datei dieses Namens, gespeichert, wie der
  Browser jeden Download speichert. Biete sie aus einem Druck-Handler an, bevor irgendetwas anderes
  abgewartet wird: Ein Browser entscheidet anhand der noch laufenden Geste, was ein Klick darf.
- **Ein Desktop** (macOS, Windows) öffnet sein Speichern-Fenster mit dem Namen, gefiltert auf seine
  Endung, und schreibt die Datei dorthin, wo die Person gewählt hat.
- **Der Medientyp** kommt aus dem Namen: `codes.txt` ist `text/plain`, `report.csv` ist `text/csv`,
  und eine Art, die das SDK nicht kennt, sind Bytes. Gib `mimeType` nur an, um zu sagen, was der Name
  nicht sagt.

Die Antwort ist ein `FileSaveOutcome`, was das Ziel ehrlich weiß: `Saved`, wenn die Datei dort
geschrieben wurde, wo die Person gewählt hat, `Cancelled`, wenn die Person das Fenster geschlossen hat,
und `Offered` vom Browser, der einer Seite nichts darüber sagt, wohin ein Download ging oder ob die
Person ihn behalten hat.

Die Telefone speichern über ihre Export-Auswahl, die [#782](https://github.com/eQuantic/equantic-ui/issues/782) realisiert. Bis dahin registriert keine
Telefon-Shell einen, also scheitert eine Komponente, die ihn verlangt, mit dem Satz, der die Fähigkeit
nennt, und eine, die `IFileSaver?` nimmt, bekommt `null`. Ein Rendern auf dem Server hat keine Person,
der es eine Datei anbieten könnte, also wirft ein Aufruf dort mit diesem Grund
([Rendern auf dem Server](#rendern-auf-dem-server)).

### Eine Person nach einer Datei fragen

*Seit **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IFileDialogs" src="src/eQuantic.UI.Primitives" -->

Der eine Weg, auf dem eine Anwendung in der Sandbox irgendetwas berührt, das ihr nicht gegeben
wurde, und der Grund, warum es `PhotonEntitlements.UserSelectedFiles` gibt.

```csharp
var folder = await Dialogs.PickFolder("Choose a folder to scan");
var report = await Dialogs.PickSavePath("report.csv",
    filters: [new FileFilter("Spreadsheets", "csv")]);
```

Null bedeutet, die Person hat ABGEBROCHEN, was eine gewöhnliche Antwort ist und keine Ausnahme: Wer
einen Dialog schließt, ist an nichts gescheitert, und eine Anwendung, die fangen muss, um das
herauszufinden, ist eine Anwendung, die es vergessen wird. `PickFiles` antwortet aus demselben Grund
mit einer leeren Liste: Ein Aufrufer, der gleich eine Schleife beginnt, sollte nicht zweimal fragen
müssen.

Rufen Sie von überall auf. Die Panels sind modal und nur auf dem Haupt-Thread erlaubt, und die
Realisierung marshallt selbst über `IUiDispatcher`, denn ein Panel, das von einem Worker-Thread
geöffnet wird, öffnet sich gar nicht: Es erscheint einfach nie, und nichts wird protokolliert.

**Ein Pfad gilt für DIESEN LAUF.** In einer Anwendung in der Sandbox überlebt die Erlaubnis, die
eine Person durch die Wahl einer Datei erteilt hat, keinen Neustart; dafür braucht es ein
Security-Scoped Bookmark, was eine andere Währung ist und noch nicht angeboten wird. Eine Anwendung,
die den Pfad speichert und ihn beim nächsten Start liest, wird ohne Erklärung abgewiesen. Nur
Desktop: Der Picker eines Telefons antwortet mit einer Scoped URL und nicht mit einem Pfad.

### Eine Datei dem System übergeben

*Seit **0.2.0-preview.49***  <!-- eq:since 0.2.0-preview.49 symbol="interface IWorkspace" src="src/eQuantic.UI.Primitives" -->

Die andere Hälfte von `IFileDialogs`: Jener fragt eine Person nach einem Pfad, dieser gibt einen
Pfad an das System zurück. Was ein Festplatten-Scanner tut, nachdem er den Übeltäter gefunden hat,
was eine Anwendung mit dem Bericht tut, den sie gerade geschrieben hat und den die Person in ihrer
Tabellenkalkulation haben will.

```csharp
Workspace.Reveal(folder);                    // zeigen, wo es IST, ausgewählt, nicht geöffnet
Workspace.OpenFile(reportPath);              // dem übergeben, dem diese Art Datei gehört
```

Jede Methode antwortet, ob das System es angenommen hat. `false` ist eine gewöhnliche Antwort und
keine Ausnahme: Ein Pfad kann zwischen einem Scan und einem Klick verschwinden. Die Linie ist, WER
falsch lag: Dass das System etwas ablehnt, wonach man hätte fragen können, ist `false`; ein
relativer Pfad, den man keinem System hätte übergeben können, ist der Fehler des Aufrufers und
wirft. `Reveal` zeigt eine Datei oder einen Ordner ausgewählt im Dateibrowser, ohne sie zu öffnen;
`OpenFile` nimmt eine DATEI und übergibt sie dem, dem ihre Art gehört. Nur Desktop, aus demselben
Grund wie die Dialoge: Ein Telefon hat ein Share Sheet und einen Document Provider, und das sind
nicht diese.

### Einen Link öffnen

*Seit **0.2.0-preview.64***  <!-- eq:since 0.2.0-preview.64 symbol="interface IUrlLauncher" src="src/eQuantic.UI.Primitives" -->

Ein Link wird dem System auf einem Desktop und auf einem Telefon gleich übergeben: ein
Einstellungsbildschirm mit einem Link auf seine eigene Datenschutzseite, ein Button "Support
kontaktieren", die Adresse eines Geschäfts, geöffnet in der Karte der Person.

```csharp
await Links.OpenUrlAsync(new Uri("https://acme.example/privacy"));   // ein Browser
await Links.OpenUrlAsync(new Uri("mailto:support@acme.example"));    // die Mail-App, sobald Program.cs mailto öffnet
if (Links.CanOpen(acmeLink)) …                                       // eine FRAGE: kein Dialog, kein Nebeneffekt
```

Jede Methode antwortet, ob das System es angenommen hat, und `false` ist eine gewöhnliche Antwort:
Hinter einem Schema kann auf dieser Maschine nichts stehen. Eine relative URL, die man keinem System
hätte übergeben können, ist der Fehler des Aufrufers und wirft. Das Öffnen ist asynchron, weil ein
iPhone erst später in einem Callback sagt, ob es den Link geöffnet hat; ein Desktop und Android
antworten sofort, und der Task ist schon erledigt.

Jede Photon-Shell realisiert ihn. Der Browser registriert keinen: Dort ist ein Link ein Anker, und
der Browser leitet ihn bereits weiter. Er ist ein eigener Kontrakt, getrennt von `IWorkspace`,
denn einen Kontrakt, der auch eine Datei im Dateibrowser zeigt, könnte ein Telefon nie
registrieren.

#### Welche Links es öffnet

*Seit **0.2.0-preview.50***  <!-- eq:since 0.2.0-preview.50 symbol="class OpenUrlPolicy" src="src/eQuantic.UI.Primitives" -->

**Eine URL wird nach Schema übergeben, und nur nach den Schemata, die Ihre Anwendung öffnet.** Eine
URL dem Betriebssystem zu übergeben übergibt sie dem, der ihr Schema beansprucht: `https` erreicht
einen Browser, was "diesen Link öffnen" bedeutet; `file` startet, was der Pfad benennt; andere
Schemata öffnen Sitzungen oder führen die Anwendung aus, die sie registriert hat. Ein Link, der in
Inhalten ankam (ein Feed-Eintrag, ein Wert, mit dem ein Server geantwortet hat), darf unter diesen
nie wählen, jede Realisierung befragt also eine `OpenUrlPolicy` vor der Plattform.
Standardmäßig übergibt sie `http`, `https` und jedes Schema, von dem die Anwendung mit
`builder.Bundle.UrlScheme(…)` deklariert hat, dass sie darauf antwortet: Das SDK kennt diese,
niemand sagt sie also zweimal. Alles andere ist eine Zeile in `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto:, ein Button "Support kontaktieren"
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // das einer anderen Anwendung oder des Systems, nach Namen
```

Eine abgelehnte URL antwortet `false`, genau wie das System bei einem Schema, das niemand
beansprucht, und die Realisierung protokolliert das Schema und die eine Zeile, die es öffnen würde.
Keine Ausnahme, denn die Policy existiert für URLs, die die Anwendung nicht geschrieben hat, und ein
feindseliger Link muss etwas sein, das ein Klick-Handler ohne `try/catch` übergeben kann. `CanOpen`
wendet dieselbe Policy an, ein davon abhängiger Button verschwindet also genau für die Links, die
`OpenUrlAsync` ablehnen würde. `file` lässt sich nicht freischalten: Eine Datei hat typisierte Türen,
`OpenFile` und `Reveal`, die prüfen, dass der Pfad existiert, und nie einen Ordner starten. Eine
Anwendung mit eigenen Regeln registriert ihre eigene `OpenUrlPolicy` vor `Build()`, und die des
Builders tritt zurück.

#### Auf einem Telefon

Ein Telefon beantwortet `CanOpen` nur für die Schemata, nach denen die Anwendung laut ihrem Manifest
fragen darf: `LSApplicationQueriesSchemes` auf iOS und `queries` ab Android 11, wo eine Anwendung,
die nichts auflistet, zu hören bekommt, dass nichts auch nur einen `https`-Link öffnet. Der Build
schreibt beide aus denselben Zeilen `builder.Workspace.Opens…`, aus denen die Policy gebaut wird
(auf Android mit den beiden Schemata des Webs), also sagt die Frage die Wahrheit, und niemand öffnet
eine `Info.plist` oder ein Manifest. Deshalb ist ein dort geöffnetes Schema auch eine Konstante: Eines,
das zur Laufzeit gebaut wird, erreicht kein Manifest, das beim Build geschrieben wird, und der Build
hält an dieser Zeile an ([`EQ3007`](Diagnostics)). Bei einer Anwendung, die ihre eigene
`OpenUrlPolicy` registriert, werden deren `Allowing(…)`-Zeilen genauso gelesen.

Was jedes davon öffnet:

- `tel:` die Telefon-App mit der Nummer darin. Den Anruf tätigt die Person.
- `sms:` die Nachrichten-App, und `mailto:` die Mail-App.
- Einen Ort, als Kartenlink: `https://maps.apple.com/?q=…` öffnet Karten auf einem iPhone, und
  `geo:0,0?q=…` (mit `Opens("geo")`) die Karten-App auf Android. Ein Aufruf öffnet einen Ort auf
  jedem System: [ein Ort auf der Karte der Person](#ein-ort-auf-der-karte-der-person).

Der iOS-Simulator hat weder die Telefon-App noch Mail, deshalb antworten `tel:` und `mailto:` dort
`false`.

#### Ein Ort auf der Karte der Person

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IMaps" src="src/eQuantic.UI.Primitives" -->

Die Adresse eines Geschäfts oder ein Treffpunkt öffnet sich mit einem Aufruf auf der Karte der
Person, und jede Shell setzt den Link zusammen, den die Karte ihres Systems annimmt: `maps.apple.com`
auf einem Mac und einem iPhone, `geo:` auf Android, `bingmaps:` auf Windows. Die Anwendung nennt den
Ort und erfährt nie, welchen Link ein System will.

```csharp
await Maps.SearchAsync("Praça do Comércio, Lisboa");        // die Karte sucht danach
await Maps.ShowAsync(38.7077, -9.1365, "Café da Baixa");    // ein Punkt, benannt
if (Maps.IsAvailable) …                                     // eine FRAGE: nichts öffnet sich
```

Jeder antwortet, ob das System ihn angenommen hat. Wo die Kartenanwendung des Systems fehlt, wie auf
einem Windows ohne Karten oder einem Android ohne Kartenanwendung, öffnet sich derselbe Ort auf der
Webseite einer Karte (Bing Maps auf Windows, Google Maps auf Android), und `false` heißt, dass nichts
auf dem Gerät eines von beiden öffnet. Eine leere Suche und Koordinaten, die kein Punkt der Erde sind,
sind ein Fehler des Aufrufers und werfen eine Ausnahme. Koordinaten werden mit einem Punkt für die
Nachkommastellen geschrieben, welche Kultur die Person auch hat.

In `Program.cs` wird nichts deklariert. Die `OpenUrlPolicy` der Anwendung beurteilt die Links, die die
Anwendung übergibt und die aus Inhalten stammen können, und diese setzt die Shell aus dem Ort zusammen,
also wird die Richtlinie nicht gefragt. Auf Android trägt der Build `geo` in die `queries` jeder
Anwendung ein, damit `IsAvailable` die Wahrheit sagt.

Jede Photon-Shell registriert `IMaps`. Der Browser registriert eines, das nicht verfügbar ist, damit eine Seite,
die es erhält, dort entsteht und ihren eigenen Link zur Webseite einer Karte zeigt.

### Passkeys

*Seit **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="interface IPasskeys" src="src/eQuantic.UI.Primitives" -->

Ein Passkey ist ein Schlüsselpaar, das das Gerät für eine Relying Party aufbewahrt: einmal erstellt
und dann benutzt, um die Challenge dieser Relying Party zu signieren, sodass sich eine Person mit der
eigenen Gerätesperre und ohne Passwort anmeldet. `IPasskeys` erstellt einen und signiert damit. Die
Relying Party, Ihr Server, schreibt die Optionen und prüft die Antwort.

```csharp
[Page("/sign-in")]
public sealed class SignInPage(IPasskeys? passkeys = null) : StatefulComponent
{
    private string? _options;
    private string _said = "";

    // Beim Öffnen des Bildschirms angefordert, damit der Druck die Zeremonie sofort startet.
    protected override void OnMount() => _ = Prepare();

    [ServerAction]
    public Task<string> BeginSignIn() => RelyingParty.RequestOptionsAsync();   // Ihre Web-Authentication-Bibliothek

    [ServerAction]
    public Task<bool> FinishSignIn(string credential) => RelyingParty.VerifyAsync(credential);

    private async Task Prepare()
    {
        if (passkeys is not { IsAvailable: true }) return;
        var options = await BeginSignIn();
        SetState(() => _options = options);
    }

    private async Task SignIn()
    {
        if (passkeys is null || _options is not { } options) return;
        var result = await passkeys.AuthenticateAsync(options);   // das Erste, was der Druck tut
        var signedIn = result.Outcome == PasskeyOutcome.Succeeded && await FinishSignIn(result.Credential!);
        var next = await BeginSignIn();
        SetState(() =>
        {
            _said = signedIn ? "Welcome back." : "Not signed in.";
            _options = next;
        });
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Sign in with a passkey", onPressed: () => _ = SignIn()),
            Text(_said, TypeRole.BodyM),
        ]);
}
```

**Das JSON der Relying Party, hin und zurück.** Die Optionen sind das Web-Authentication-JSON des W3C,
das die Bibliothek Ihres Servers schreibt (fido2-net-lib in .NET, SimpleWebAuthn, py_webauthn), allein
oder unter einem Member `publicKey`, und `Credential` ist das JSON, das sie prüft
(`RegistrationResponseJSON` aus `CreateAsync`, `AuthenticationResponseJSON` aus `AuthenticateAsync`).
Die Komponente reicht den Text in beide Richtungen nur weiter und begegnet nie einem Feld, einer
base64url-Zeichenkette oder einem `ArrayBuffer`.

**Fordern Sie die Optionen beim Öffnen des Bildschirms an.** Safari führt eine Zeremonie nur innerhalb
der Geste der Person aus, und eine Server Action, auf die zwischen dem Druck und dem Aufruf gewartet
wird, kann sie verbrauchen. Safari lehnt dann so ab, wie es eine Person ablehnt, die abgebrochen hat,
und die Seite liest `Cancelled`. Fordern Sie sie beim Öffnen des Bildschirms an, starten Sie die
Zeremonie als Erstes im Druck und fordern Sie nach jeder Zeremonie neue an, denn eine Challenge gilt
für genau eine. Und sie gilt nur eine Weile: Ein Bildschirm, der seine Optionen behält, während er
unbenutzt bleibt, erneuert sie über eine Uhr (`IClock`), innerhalb der Lebensdauer, die seine Relying
Party einer Challenge gibt, und startet keine Zeremonie mit älteren Optionen, denn der Server würde die
Antwort ablehnen und ein dafür erstellter Passkey bliebe auf dem Gerät, ohne dass etwas ihn erfasst.
Die Seite `/passkeys` des Dashboard-Samples tut beides.

| Ergebnis | Was passiert ist |
|---|---|
| `Succeeded` | `Credential` trägt das JSON, das der Server prüft |
| `Cancelled` | Die Person hat abgebrochen, oder die Zeremonie ist abgelaufen (Web Authentication meldet beides absichtlich gleich), oder in Safari eine verbrauchte Geste |
| `AlreadyRegistered` | Eine Erstellung, die das Gerät abgelehnt hat, weil es einen Passkey hält, den die Optionen ausgeschlossen haben: Lassen Sie die Person sich damit anmelden |
| `Failed` | Jede andere Ablehnung: Optionen, die nicht das JSON sind, eine Relying Party, die nicht zur Adresse der Seite passt |
| `Unavailable` | Dieser Host kann keine Zeremonie ausführen. Es ist die Null des Ergebnisses, ein Ergebnis, das niemand ausgefüllt hat, liest sich also nie als Anmeldung |

Ein Cancellation Token, das einem der beiden Aufrufe übergeben wird, bricht die Zeremonie ab, die dann
`Cancelled` antwortet.

**Wo es läuft.** Im Browser, in einem sicheren Kontext: eine https-Seite oder localhost während der
Entwicklung. Außerhalb davon ist `IsAvailable` `false`. Das Rendern auf dem Server erhält ein
abwesendes, und die nativen Shells noch keines: Apple, Android und Windows realisieren es in
[#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) und
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020).

**Prüfen ist Sache des Servers.** Das Gerät erstellt und signiert, und nichts im SDK prüft eine
Signatur oder eine Attestierung. Die Seite `/passkeys` des Dashboard-Samples zeigt den Hin- und
Rückweg mit einer Relying Party, die nur prüft, ob ihre Challenge zurückkam, und sagt das auf der
Seite selbst.

#### Unter Windows

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class WindowsPasskeys" src="src/eQuantic.UI.Native.Shell.Windows" -->

Eine Photon-App unter Windows erstellt und verwendet einen Passkey über die Abfrage, die das System
zeichnet und die Windows Hello, einen Sicherheitsschlüssel und ein Telefon erreicht, wie es ein
Browser auf demselben PC tut ([#1020](https://github.com/eQuantic/equantic-ui/issues/1020)). Die Seite ist dieselbe: Das JSON der Relying Party geht
hinein, ihr JSON kommt heraus, und die Ausgänge sind dieselben.

- **Die Optionen nennen ihre Relying Party**: die `rp.id` einer Erstellung und die `rpId` einer
  Anmeldung. Ein Browser nimmt die Domain der Seite, wenn sie fehlen; eine Desktop-App hat keine
  Seite, daher enden Optionen ohne sie in `Failed`. Die Bibliothek der Relying Party schreibt sie,
  wenn sie ihre Domain kennt.
- **Der Ursprung ist der der Relying Party selbst.** Die Client-Daten, die der Authenticator
  signiert, tragen `https://` und die ID der Relying Party als Ursprung, den die Bibliothek des
  Servers erwarten soll.
- **Das Fenster zeichnet weiter.** Die Zeremonie läuft in einem eigenen Thread, ihre Abfrage gehört
  dem Fenster der App.

## Antworten, die nicht stillhalten

`ILocation`, `IMotionSensor` und `INetworkStatus` sind die, deren Antwort sich ÄNDERT, sie geben aus
`Subscribe` also ein `IDisposable` zurück statt eines Werts. Geben Sie es frei, wenn die Komponente
verschwindet, sonst überlebt das Abonnement das, was es aktualisiert hat.

`IClock` ist die, deren Antwort NICHTS ALS Änderung ist, und sie ist, was ein Bildschirm braucht,
der sich selbst weiterbewegt: ein Karussell, ein Live-Zähler, ein Status, der pollt. Alles andere
hier reagiert auf etwas, das eine Person getan hat.

```csharp
public sealed class Carousel(IClock clock) : StatefulComponent
{
    private IDisposable? _tick;
    private int _slide;

    protected override void OnMount() =>
        _tick = clock.Every(TimeSpan.FromSeconds(4), () => SetState(() => _slide = (_slide + 1) % 3));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

Das Paar ist der Kontrakt: `OnMount` abonniert, `OnUnmount` gibt frei, und ohne die zweite Hälfte
lässt jede Navigation einen Timer gegen eine Komponente laufen, die niemand sehen kann. Auf einem
SERVER tickt die Uhr nie, was die richtige Antwort ist und keine fehlende: Ein Server rendert einen
Frame, das erste Bild ist also der Zustand, mit dem die Komponente gebaut wurde, und das Ticken
beginnt bei der Hydration. Ein Telefon, das zehn Minuten in einer Tasche verbracht hat, kommt zu
EINEM Tick zurück, nie zu sechshundert.

Sie ist bewusst eine PERIODISCHE Uhr und keine Frame-Uhr. Was sich in jedem Frame bewegt, nimmt die
[Frame-Uhr](#die-frame-uhr), `IFrameTicker`, und die meiste Bewegung braucht keine von beiden: Das
`Transition` eines Stils lässt sie gleiten.

`INetworkStatus` meldet **Erreichbarkeit, wie die Plattform sie sieht**, kein Versprechen, dass ein
bestimmter Host antworten wird. Eine Anwendung, die ein veraltetes "online" zeigt, ist schlechter
als eine, die nichts sagt.

## Berechtigungen

`PermissionState` hat vier Antworten, und die dritte ist die, die Anwendungen vergessen:

- `NotDetermined`: nie gefragt. Fragen zeigt die Abfrage des Systems.
- `Granted`.
- `Denied`: abgelehnt, und **erneut zu fragen bewirkt nichts**. Nur die Einstellungen des Systems
  können es ändern, ein Button, der erneut fragt, ist also ein Button, der nichts tut; schicken Sie
  die Person stattdessen in die Einstellungen.
- Die Plattform kann auch eine Einschränkung melden, die der Nutzer gar nicht aufheben kann.

Auf Native kommen die Texte, die das Betriebssystem bei der Abfrage zeigt, vom Builder in `Program.cs`:

```csharp
builder.Capabilities.UseCamera("Scan a barcode to add an item.");
```

Der Build liest sie in das Manifest der Plattform (`Info.plist`, das Android-Manifest), der Grund,
den ein Nutzer liest, steht also einmal da, in der Anwendung. Er muss eine Konstante sein.

> **Wandert per NAME hinüber, nie per Ordinalzahl.** Das Manifest gleicht den String der Fähigkeit
> ab. Per Ordinalzahl würde ein Wert, der in die Mitte eines Enums eingefügt wird, in einem
> ausgelieferten Manifest aus Location Motion machen: der Build grün, und die Anwendung fragte nach
> der falschen Berechtigung.

### Der Zustand des Netzes fragt niemanden

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

`INetworkStatus` braucht auf Android eine Berechtigung, die bei der Installation der App erteilt und niemandem gezeigt
wird. Deshalb nimmt die Methode keinen Grund:

```csharp
builder.Capabilities.UseNetworkStatus();   // kein Grund: niemand bekommt je einen zu sehen
```

Ohne die Zeile verweigert Android schon das erste Lesen des Netzzustands. Ein iPhone, ein Mac und Windows verlangen
nichts, und dort ändert die Zeile nichts.

### Eine Fähigkeit wartet auf ihre API

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

Eine Fähigkeit wird nur deklariert, wenn eine API des SDK sie nutzt. `Microphone`, `PhotoLibraryAdd`, `Contacts` und
`Notifications` haben noch keine, daher lässt `builder.Capabilities.Use(DeviceCapability.Contacts, …)` den Build mit
[`EQ3008`](Diagnostics-de) fehlschlagen, das die Fähigkeit nennt: App Review und Google Play lehnen eine App ab, die
eine Berechtigung anfordert, die sie nicht nutzt. Jede kommt mit ihrer API zurück.

Eine App, deren eigener Plattformcode eine davon nutzt, deklariert die Berechtigung jeder Plattform selbst: Apples Satz
mit `builder.Bundle.Key("NSMicrophoneUsageDescription", "…")` und die von Android mit dem Attribut
von .NET for Android, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`.

## Welche Shell antwortet

Eine Komponente fragt nie, auf welchem Ziel sie ist. Wer Ziele auswählt, muss trotzdem wissen, was
jedes übergibt, dies ist also die Antwort je Kontrakt, für die nativen Shells:

<!-- eq:shell-realizations -->
| Kontrakt | macOS | iOS | Android | Windows |
|---|---|---|---|---|
| `IPhotoLibrary` | ✓ | ✓ | ✓ | ✓ |
| `ICamera` | ✓ | ✓ | ✓ | nicht verfügbar |
| `ILocation` | ✓ | ✓ | ✓ | nicht verfügbar |
| `IBiometrics` | ✓ | ✓ | ✓ | nicht verfügbar |
| `IMotionSensor` | ✓ | ✓ | ✓ | nicht verfügbar |
| `INetworkStatus` | ✓ | ✓ | ✓ | ✓ |
| `ITextClipboard` | ✓ | ✓ | ✓ | ✓ |
| `IAppStorage` | ✓ | ✓ | ✓ | ✓ |
| `ISecretStore` | ✓ | ✓ | ✓ | ✓ |
| `IDeepLinks` | ✓ | ✓ | ✓ | ✓ |
| `IAppLifecycle` | ✓ | ✓ | ✓ | ✓ |
| `IFileDialogs` | ✓ | `null` | `null` | ✓ |
| `IFileSaver` | ✓ | `null` | `null` | ✓ |
| `IFilePicker` | `null` | `null` | `null` | ✓ |
| `IWorkspace` | ✓ | `null` | `null` | ✓ |
| `IUrlLauncher` | ✓ | ✓ | ✓ | ✓ |
| `IPasskeys` | `null` | `null` | `null` | ✓ |
| `IMaps` | ✓ | ✓ | ✓ | ✓ |

- **✓**: Die Shell hat eine Realisierung. Ob DIESE Maschine die Hardware hat, bleibt die eigene
  Antwort des Kontrakts: `IMotionSensor.IsAvailable` ist `false` auf einem Mac, der die API hat und
  keinen Sensor.
- **nicht verfügbar**: Die Shell registriert ein Objekt, dessen `IsAvailable` immer `false` ist,
  eine für ein Telefon geschriebene Seite wird dort also trotzdem konstruiert und zeigt ihren Zweig
  "nicht auf diesem Gerät".
- **`null`**: Die Shell registriert nichts, und der Dienst löst zu `null` auf. `IFileDialogs` und
  `IWorkspace` sind Desktop-Kontrakte, und das ist ihre Antwort auf einem Telefon.

`IPasskeys` hat keine Zeile: Noch keine native Shell realisiert es, deshalb löst es auf jeder zu
`null` auf, bis [#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) und
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020). Und `IFileSaver` ist auf den Telefonen `null`, bis [#782](https://github.com/eQuantic/equantic-ui/issues/782) ihre Export-Auswahl realisiert.

Der Browser ist [der nächste Abschnitt](#das-web).

### Die Kamera auf einem Telefon

`ICamera` antwortet auf Android wie auf iOS (*Seit 0.2.0-preview.62*).

```csharp
public sealed class ScanPage(ICamera? camera) : StatefulComponent
{
    private ICameraSession? _session;

    private async void StartAsync()
    {
        if (camera is null) return;
        var session = await camera.StartPreviewAsync();   // fragt, solange das System noch fragt, null bei Ablehnung
        SetState(() => _session = session);
    }

    public override VisualNode Build(ComponentContext context) =>
        CameraPreview(_session, 320, 320, cornerRadius: new CornerRadii(24), label: "Scanner");
}
```

- **Die Berechtigung steckt in `StartPreviewAsync`.** Es zeigt die Abfrage des Systems, wann immer
  das System noch eine zeigt, und antwortet `null`, wenn die Person ablehnt. `Permission` liest
  `Denied` nur, wenn erneutes Fragen nichts zeigen würde, was das Wort auf jedem Ziel bedeutet: Auf
  iOS ist das die erste Ablehnung, und auf Android 11 und neuer die zweite, nach einer Ablehnung
  liest es dort also noch `NotDetermined`, und ein zweites Fragen zeigt die Abfrage. Android selbst
  sagt nur "erteilt" oder "nicht": Die Shell merkt sich die letzte Antwort, und die unterscheidet
  eine nie erfragte Berechtigung von einer endgültig abgelehnten.
- **Frames kommen als Pixel an**, aufrecht für die Art, wie das Gerät gehalten wird. Die Vorschau
  ist ein gewöhnlicher Knoten: Sie beschneidet, nimmt einen Eckenradius und liegt unter allem, was
  über sie gezeichnet wird.
- **`Capture()`** gibt den Frame auf dem Bildschirm als kodiertes Standbild zurück (`image/jpeg` auf
  Android).
- **Die Kamera schließt, wenn die Anwendung den Bildschirm verlässt**, und öffnet wieder, wenn sie
  zurückkommt, in derselben Sitzung. Eine Anwendung, die nur pausiert und noch sichtbar ist, neben
  einem anderen Fenster oder unter einer Abfrage des Systems, behält ihre Vorschau.

## Das Web

Der Browser realisiert, was er ehrlich kann (Fotos und [Dateien](#dateien-auswählen) über ein Datei-Eingabefeld, Kamera, Standort und
Netzwerk über ihre Web-APIs, einen [Passkey](#passkeys) über Web Authentication in einem sicheren
Kontext), und registriert den Rest als **nicht verfügbar statt abwesend**, eine
Seite, die eine Fähigkeit nimmt, erhält also trotzdem ein Objekt und zeigt ihren Fallback, statt an
der Konstruktion zu scheitern.

Eine Seite nimmt auf jedem Ziel, was sie braucht, über ihren Konstruktor:

```csharp
public sealed class ProfilePage(IPhotoLibrary photos) : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) =>
        photos.IsAvailable ? Button(child: "Choose a picture", onPressed: Pick) : Text("No library here");
}
```

Nativ löst `ActivatorUtilities` sie auf. Im Browser löst der transpilierte Konstruktor sie selbst
auf, über den NAMEN der Schnittstelle: Ein C#-Typ existiert dort zur Laufzeit nicht, aber
`IPhotoLibrary` als String schon, und beide Seiten sind sich darüber einig.

Welche Konstruktorform sie auch deklariert: Ein Abschnitt mit primärem Konstruktor,
`PairLoop(IClock clock)`, löst seine Uhr so auf wie einer, der ausgeschrieben ist.

Es übergibt sie auch niemand. Die Abhängigkeit verlässt den emittierten Konstruktor, sie verlässt
also auch die AUFRUFSTELLE und die generierte Factory: `Quark(mood, size)` ist die ganze Signatur,
die ein Aufrufer sieht, und `new Quark(clock, mood, size)` in C# lässt die Uhr auf dem Weg hinaus
fallen, statt jedes Argument danach um eine Stelle zu verschieben. Die Regel wird das Modell
gefragt, nicht aus einem Namen geraten: Ein Konstruktorparameter, dessen Typ eine SCHNITTSTELLE ist,
ist eine Abhängigkeit, alles andere sind Daten, die der Aufrufer übergibt. Eine Komponente nimmt,
was sie zeichnet (ein Label, eine Variante, einen Callback), und nichts davon ist je eine
Schnittstelle. (`IReadOnlyList<T>` und `IEnumerable<T>` sind Daten, ausdrücklich.)

### Eine Schnittstelle, die ein Wert ist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

Eine Komponente nimmt auch Werte entgegen, die gegen eine Schnittstelle geschrieben sind: die Regel, durch die die
Eingaben eines Feldes gehen, die Art, wie eine Zeile ihr Zeichen zeichnet. Nur die Schnittstelle selbst kann das
sagen, und sie sagt es mit `[NotAService]`:

```csharp
[NotAService]
public interface IRowMark
{
    VisualNode Draw(string name);
}

public sealed class PersonRow(string name, IRowMark mark) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children: [mark.Draw(name), Text(name)]);
}
```

`PersonRow(name, new Initials())` übergibt ihn, in C#, in der Factory und im Browser. Die Schnittstellen des SDK, die
eine Komponente so entgegennimmt, darunter `ITextInputFormatter`, tragen die Markierung bereits. Eine, die eine
markierte erweitert, sagt es für sich selbst noch einmal.

Eine Seite baut der Container, also übergibt er ihr das `IRowMark`, das die App registriert, wie er ihr einen Dienst
übergibt. Eine Komponente, die die Seite zeichnet, übergibt ihr stattdessen selbst eines.

### Eine eigene Klasse für eine Fähigkeit

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="class CapabilityRegistrations" src="src/eQuantic.UI.Compiler" -->

Die Klasse, die Sie für eine Schnittstelle des SDK registrieren, antwortet überall für sie: auf dem Server, auf Photon und im Browser.

```csharp
builder.Services.AddSingleton<IAnalytics, LoggedAnalytics>();

public sealed class LoggedAnalytics : IAnalytics
{
    public void Track(string eventName, Dictionary<string, object?>? data = null) => Console.WriteLine(eventName);
}
```

Eine Seite, die `IAnalytics` nimmt, bekommt `LoggedAnalytics`, und eine Komponente der Bibliothek, die selbst nach einer Fähigkeit
fragt, ebenso: `CookieConsent` liest das `IConsent`, das Sie registrieren, `FileUpload` den `IFilePicker` und die `IUploads`,
`Markdown` das `ITextClipboard`. Die Lebensdauer ist die, die Sie schreiben, und die Reihenfolge neben `AddUI()` spielt bei
`AddSingleton`, `AddScoped` oder `AddTransient` keine Rolle.

**Eine Antwort allein für den Server** ist eine Klasse mit der Markierung `[ServerOnly]`. Der Browser antwortet dann mit seiner eigenen
Klasse, als hätten Sie nichts registriert:

```csharp
[ServerOnly]
public sealed class SessionStorage(IHttpContextAccessor requests) : IAppStorage { … }
```

Eine Klasse ohne die Markierung geht in den Browser, also lässt eine, die eine Datei liest oder die Anfrage nimmt, den Build scheitern,
und die Meldung nennt die Markierung. Dasselbe gilt für eine Registrierung, deren Klasse der Build nicht erkennen kann,
[`EQ2116`](Diagnostics-de#eq2116-ein-eigener-service-der-app-im-browser): zwei Klassen für eine Fähigkeit, auch die eines Pakets neben einer eigenen, oder eine Klasse, die eine
Factory oder eine Instanz übergibt. Registrieren Sie die Klasse selbst.

Was der Build liest, sind `AddSingleton`, `AddScoped`, `AddTransient` und ihre `TryAdd`-Formen, in Ihren Quellen. Ein `TryAdd` zählt, wo
der Build erkennen kann, dass es vor `AddUI()` läuft, und eine Factory, die nur die Schnittstelle nennt, lässt die Klasse des Browsers
antworten.

## Eine Komponente mitten in einem Baum

*Seit **0.2.0-preview.18***  <!-- eq:since 0.2.0-preview.18 symbol="class CapabilityScope" -->

```csharp
public sealed class CopyButton : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        context.GetService<ITextClipboard>() is { } clipboard
            ? IconButton(Icons.Copy, "Copy", onPressed: () => clipboard.Write(_code))
            : new Box();   // keine Zwischenablage hier, also nichts zeichnen statt eines toten Buttons
}
```

Konstruktor-Injektion bleibt die bessere Antwort, wo sie passt: explizit, testbar, in der Signatur
lesbar. Aber sie reicht nur bis zur SEITE. Ohne dies muss alles darunter dasselbe von Hand gereicht
bekommen: Eine Karte mit einem Kopieren-Button braucht ein `ITextClipboard`, der Artikel darüber
trägt also eines, das er nie benutzt, und der Abschnitt darüber trägt es ebenfalls. Eine
Komponente, die einen Bedarf bekommt, erzwingt eine Änderung in jedem Vorfahren zwischen ihr und
der Seite.

`context.GetService<T>()` antwortet null, wenn das Ziel die Fähigkeit nicht hat, was die Antwort
ist, die der Aufrufer jeder Fähigkeit ohnehin behandeln muss.

WOHER aufgelöst wird, ist Sache des Hosts: SSR nutzt den Container der ANFRAGE (eine
Scoped-Registrierung funktioniert also, und die eigenen Registrierungen einer Seite gewinnen), der
Browser nutzt seine eigene Fassung, die eine Seite nur herunterlädt, wenn sie danach fragt, und eine
Photon-Anwendung nutzt die der Shell. Die Komponente stellt überall dieselbe Frage.

## Wo es keinen Kontext gibt

*Seit **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="protected T? GetService<T>()" src="src/eQuantic.UI.Primitives/Nodes/UiComponent.cs" -->

```csharp
public sealed class PairLoop : StatefulComponent
{
    private IDisposable? _tick;

    protected override void OnMount() =>
        _tick = GetService<IClock>()?.Every(Beat, () => SetState(() => _step++));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

`OnMount` ist der Ort, an den ein Abonnement gehört. Es läuft einmal, auf der Instanz, die der
Reconciler behält, und es bildet ein Paar mit `OnUnmount`, was verhindert, dass eine verlassene
Seite ewig weitertickt. Es erhält keinen `ComponentContext`, deshalb hat die Komponente einen eigenen
Accessor, und das Abonnement bleibt außerhalb von `Build`, der einen Methode, die das Framework
wiederholt aufruft.

Der Accessor an der Komponente antwortet genau das, was `context.GetService<T>()` antwortet, von
überall in der Komponente: ein Lifecycle-Hook, ein Event-Handler, `Build` selbst.

## Was eine fehlende Fähigkeit tut

*Seit **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static T Require<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

Das C# sagt es schon, das Framework liest es also, statt noch einmal zu fragen:

| Geschrieben | Auf einem Ziel, das sie hat | Auf einem Ziel, das sie nicht hat |
|---|---|---|
| `IClock clock` | die Fähigkeit | ein Fehler, der die Fähigkeit und die Komponente nennt |
| `IClock? clock` | die Fähigkeit | `null`, das die Komponente behandelt |

Ein Parameter, der nicht nullable ist, ist das Versprechen der Komponente, dass sie ohne ihn nicht
arbeiten kann, ein ihr übergebenes `null` scheitert also später, in Code, der Fähigkeiten nie
erwähnt, auf dem einen Ziel, auf dem der Bildschirm kaputt ist. Die Meldung nennt, welche Fähigkeit,
welche Komponente und beide Auswege: sie beim Host registrieren oder den Parameter als nullable
deklarieren. Beide Ziele sagen es, sonst wäre der Browser der nachsichtige, und der Fehler
existierte nur dort.

Eine Datei mit deaktiviertem Nullable gibt in keine Richtung ein Signal, eine fehlende Fähigkeit
ist dort also `null`, und die Komponente behandelt es.

## Eine in einem Test übergeben

*Seit **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static IDisposable With<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

```csharp
using var _ = CapabilityScope.With<IClock>(fake);

var owner = new ComponentBoundary().Owner();
owner.Build(new PairLoop(), new ComponentContext(theme), WindowSizeClass.Compact, rebuildAll: true);
owner.EndFrame();
```

Eine Fähigkeit, über dem, was schon gilt, bei Dispose zurückgestellt. Verschachtelung setzt sich
zusammen. Die Sektion wird gemountet, wenn das Bild endet, das sie gebaut hat, also fragt ihr
`OnMount` innerhalb des Bereichs nach der Uhr (*Seit 0.2.0-preview.64*), und ein Test ruft
`NotifyMounted` nie auf: Das tut nur der Besitzer des Baums. Der Besitzer kommt von `new ComponentBoundary().Owner()` (*Seit 0.2.0-preview.68*), der ihm die Fehlergrenze übergibt, durch die jedes Ziel baut, sodass ein Build, der wirft, eingegrenzt und gemeldet wird wie in der App.

## Rendern auf dem Server

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class AbsentCapabilities" -->

Dieselbe Seite muss **auf dem Server renderbar** sein, und der Server hat keine Kamera. Jede
Fähigkeit löst dort zu einer ABWESENDEN Realisierung auf: Sie meldet sich als nicht verfügbar und
gibt nichts zurück.

Ohne sie ließe sich die Seite gar nicht konstruieren: kein Konstruktor, den der Container erfüllen
könnte, und die Anfrage endete in einem 500. Die eine Seite, die etwas tut, wäre die eine Seite,
die ein Crawler nie sieht, und die Besucherin würde auf JavaScript warten, nur um zu erfahren, dass
es die Seite gibt.

Abwesend, bewusst, und nicht simuliert. In einem Rechenzentrum gibt es keine Kamera, und das
`localStorage` der Besucherin liegt auf der Maschine der Besucherin, ein serverseitiger Fake wäre
also schlimmer als das Scheitern: Die Seite würde das eine rendern, der Browser das andere
hydrieren, und die Abweichung würde dem Reconciler angelastet. Die Seite nimmt den
Verfügbarkeitszweig, den sie ohnehin haben muss, und die echte Fähigkeit des Client-Boots ersetzt
den Fallback beim ersten Rendern des Clients.

Das gilt für alles, was die Seite aus der Antwort entscheidet, Attribute und Text eingeschlossen.
Ein Button, geschrieben als `Disabled = saver is not { IsAvailable: true }`, kommt deaktiviert vom
Server, und die Hydration behält das Element, das der Server geschrieben hat, und gibt ihm die
Attribute und den Text des Browsers: Sobald die Seite dort läuft, wo eine Datei gespeichert werden
kann, ist der Button aktiviert, ohne auf ein zweites Rendern zu warten.

`INetworkStatus` ist die Ausnahme, und die Ausnahme ist der Punkt: Offline zu melden würde das
Offline-Banner in das Markup einbacken, das jeder Crawler und jedes erste Bild sieht, für Besucher,
die gerade bewiesen haben, dass sie online sind, indem sie die Seite abgerufen haben. Es antwortet
online.

`IFileSaver` ist die Ausnahme in die andere Richtung: Sein abwesender Saver meldet `IsAvailable` als
`false` und WIRFT, wenn er aufgerufen wird, mit dem Grund. Eine Auswahl, die nichts wählt, erscheint als
„noch nichts gewählt", was stimmt; ein Speichern, das nichts täte, würde der Seite sagen, die Person
habe eine Datei, die sie nie bekommen hat. Eine Seite, die einen nimmt, rendert trotzdem, da nur der
Aufruf scheitert, und ein Aufruf gehört in einen Druck-Handler, der im Browser läuft.

> Mit `TryAdd` registriert, eine Anwendung mit einer echten serverseitigen Antwort (ein Speicher,
> der von der Sitzung des Nutzers gestützt wird) registriert also ihre eigene, mit `[ServerOnly]` markiert, und gewinnt.
