# Uploads

> 🌐 Diese Seite auf: [English](Uploads) · [Português](Uploads-pt-BR) · [Español](Uploads-es) · [Français](Uploads-fr) · **Deutsch**

Dateien, die eine Person an den eigenen Server der App sendet: ein 3D-Modell zum Drucken, ein PDF zum
Anhängen, eine Tabelle zum Importieren. Die App erklärt **was sie annimmt** einmal, in C#, das Seite
und Server beide lesen, setzt ein `FileUpload` auf die Seite und erhält jede Datei in einer **Server
Action** als `UploadedFile`, das sie als Stream liest. Alles dazwischen, die Teile, der Fortschritt,
eine abbrechende Verbindung, eine mittendrin neu geladene Seite, übernimmt das SDK.

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class UploadPolicy" src="src/eQuantic.UI.Primitives" -->

## Was die App annimmt

```csharp
public static class Uploads
{
    public static readonly UploadPolicy Models = new("models",
        filters: [new FileFilter("3D models", "stl", "obj", "3mf")],
        maxSize: 250 * 1024 * 1024);
}
```

Eine Richtlinie hat einen Namen, unter dem der Server sie kennt, die Formate, die sie annimmt (eine
leere Liste nimmt jede Datei an), und die größte Datei, die sie nimmt. `requireSignedIn: true` behält
sie angemeldeten Personen vor.

Der Server nimmt die Richtlinien an, die die App in `Program.cs` nennt, und `MapUI()` bildet den
Endpunkt ab, an den die Seite sendet:

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads.Accept(Uploads.Models)));
```

**Die Richtlinie ist auf beiden Seiten die Regel.** Die Seite fragt `policy.RefusalOf(name, size)`,
bevor sie ein Byte sendet, und der Server fragt dieselbe Regel noch einmal, mit denselben Worten, was
auch immer die Seite durchgelassen hat: "Only .stl, .obj, .3mf files are accepted here.", "The file is
larger than the 262144000 bytes accepted here." Eine Ablehnung des Servers (eine Richtlinie, die er
nicht annimmt, ein Besucher unter einer Richtlinie, die eine Anmeldung verlangt, zu viele unfertige
Uploads) erreicht die Seite als ihr kurzer Grund, auf Englisch.

## Eine Seite, die Dateien annimmt

```csharp
[Page("/models")]
public sealed class ModelsScreen : StatefulComponent
{
    private string _saved = "";

    [ServerAction]
    public async Task<string> SaveModel(UploadedFile model)
    {
        await using var content = await model.OpenRead();
        // … store it where the app keeps its data …
        await model.Delete();
        return model.Name;
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            FileUpload(Uploads.Models, onCompleted: model => _ = Save(model)),
            Text(_saved, TypeRole.BodyM),
        ]);

    private async Task Save(UploadedFile model)
    {
        var name = await SaveModel(model);
        SetState(() => _saved = $"Saved {name}");
    }
}
```

`FileUpload` zeichnet eine Fläche, auf der Dateien abgelegt werden, einen Button, der die Person nach
ihnen fragt (der Weg für Tastatur und Screenreader), und eine Zeile pro Datei mit ihrem Fortschritt,
ihrem Zustand, **Pausieren**, **Fortsetzen**, **Abbrechen** und, wenn sie fehlschlug, dem Grund. Was
ankommt oder fehlschlägt, wird angesagt. Die Worte sind die des SDK, in jeder Kultur, die das SDK
mitbringt; `label:` und `hint:` ersetzen die Einladung und die Zeile, die sagt, was die Fläche annimmt.
`multiple: false` nimmt eine Datei nach der anderen.

`onCompleted` erhält jede Datei, sobald ihr letztes Byte angekommen ist. Die Seite reicht sie an ihre
eigene Server Action weiter, und der Server bindet den Parameter allein über die Id des Uploads: Name,
Typ, Größe und Richtlinie sind die, die er beim Start des Uploads aufgezeichnet hat, was auch immer die
Seite neben der Id gesendet hat. Er bindet die Datei nur für die Person, die sie hochgeladen hat, und
erst, wenn sie vollständig ist.

`OpenRead` liest den Inhalt dort, wo der Server ihn aufbewahrt, und `Delete` entfernt ihn. Beide
gehören dem Server (`[ServerOnly]`): Client-Code, der eines davon aufruft, wird beim Build abgelehnt
([EQ2010](Diagnostics-de)).

## Wie eine Datei reist

- **In Teilen von 8 MB**, jeder beantwortet, bevor der nächste gesendet wird, sodass der Fortschritt
  innerhalb eines Teils läuft und keine Anfrage in die Nähe der 30 MB kommt, die ein Server
  standardmäßig in einer annimmt.
- **Ein fehlgeschlagener Teil wird erneut gesendet**, nach einer wachsenden Pause (0, 1, 3, 5 und 10
  Sekunden), ab dem Offset, den der Server nach eigener Auskunft hält. Nach der letzten Pause schlägt
  der Upload mit "The connection to the server was lost." fehl.
- **Eine neu geladene Seite macht weiter.** Die Adresse des Uploads wird im Browser unter Name, Größe,
  Datum und Richtlinie der Datei gemerkt: Wird dieselbe Datei erneut gewählt, fragt die Seite den
  Server, wie viel davon angekommen ist, und sendet den Rest. Eine Datei, deren Fläche den Bildschirm
  verlässt, pausiert und macht auf dieselbe Weise weiter.
- **Abbrechen entfernt ihn**, auch auf dem Server.

Das Protokoll ist tus 1.0, gesprochen von der Laufzeit des Browsers und vom Server; keine Seite nennt
es.

## Wo der Server sie aufbewahrt

```json
{
  "EQuantic": {
    "Uploads": {
      "Folder": "uploads",
      "Expiry": "1.00:00:00",
      "MaxUnfinished": 5,
      "MaxUploadsPerOwner": 100,
      "MaxBytesPerOwner": 1073741824,
      "MaxTotalUploads": 10000,
      "MaxTotalBytes": 10737418240
    }
  }
}
```

Der Ordner ist ein **Zwischenlager**: Jeder Upload, fertig oder nicht, wird entfernt, wenn sein Ablauf
vorbei ist, also legt die Server Action ab, was sie erhalten hat, wo die App ihre Daten aufbewahrt. Ohne
`Folder` nutzt der Server einen eigenen Ordner unter dem temporären Ordner des Systems und protokolliert,
welchen.

Ein Upload gehört dem, der ihn begonnen hat: der angemeldeten Person oder dem Browser, über ein
HttpOnly-Cookie (`eq-uploads`). Niemand sonst setzt ihn fort, liest seinen Offset, löscht ihn oder
erhält ihn in einer Action. Eine Seite einer anderen Website wird abgelehnt, nach derselben Regel und
demselben `EQuantic:ServerActions:AllowedOrigins` wie die Server Actions.

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxTotalBytes { get; set; }" src="src/eQuantic.UI.Server" -->

Was der Server aufbewahrt, ist begrenzt, für jede Person und für alle zusammen, und ein fertiger Upload
zählt bis zu seinem Ablauf: `MaxUploadsPerOwner` (100) und `MaxBytesPerOwner` (1 GiB) für eine Person,
`MaxTotalUploads` (10.000) und `MaxTotalBytes` (10 GiB) für den ganzen Speicher. Ein Browser, der kein
Cookie sendet, ist jedes Mal eine neue Person, daher halten nur die Grenzen des Speichers ein Skript an,
das nie eines behält. Ein Upload über einer Grenze an Uploads wird mit 429 abgelehnt, über einer Grenze an
Bytes mit 413, jeweils mit der Grenze genannt.

Der Server sagt, was jede Datei ist: ihr Typ ist der, den ihre Endung nennt, wie die statischen Dateien
von ASP.NET Core ihn lesen, nie der, den das Gerät gesendet hat, und ihr Name behält keinen Ordner, kein
Steuerzeichen, kein Zeichen, das ein Dateisystem ablehnt, keinen der Namen, die Windows für seine Geräte
reserviert, und ist nie `.` oder `..`. Ein `Folder` unter dem Web-Root hält die App beim Start an, da die
statischen Dateien jeden Upload ausliefern würden. Das Cookie `eq-uploads` ist `Secure`, außer bei
einfachem HTTP an die Maschine selbst oder eine Adresse des lokalen Netzes, sodass eine App hinter einem Proxy, der TLS beendet, es ohne
weitergeleitete Header richtig schreibt.

## Eigenes zeichnen

`FileUpload` ist über die [Capability](Capabilities-de) `IUploads` gezeichnet, die eine Seite nimmt, um
etwas anderes zu zeichnen: ein Bild als Avatar, einen Fortschritt in einer Werkzeugleiste.

```csharp
public sealed class ModelButton(IFilePicker? picker, IUploads? uploads) : StatefulComponent
{
    private Upload? _upload;
    private IDisposable? _changes;

    protected override void OnUnmount() => _changes?.Dispose();

    public override VisualNode Build(ComponentContext context) => _upload switch
    {
        null => Button("Send a model", onPressed: () => _ = Choose()),
        { State: UploadState.Failed } failed => Text(failed.Error ?? "", TypeRole.BodyM),
        { State: UploadState.Completed } => Text("Sent", TypeRole.BodyM),
        var sending => ProgressBar((float)sending.Sent / sending.Size, label: "Sending the model"),
    };

    private async Task Choose()
    {
        if (picker is null || uploads is null) return;
        if (await picker.PickFileAsync(Uploads.Models.Filters) is not { } file) return;
        var upload = uploads.Start(file, Uploads.Models);
        _changes?.Dispose();
        _changes = upload.Subscribe(_ => SetState(() => { }));
        SetState(() => _upload = upload);
    }
}
```

`Start` antwortet sofort mit dem `Upload`, der von selbst weiterläuft. Sein `State` ist `Waiting`,
`Sending`, `Paused`, `Completed`, `Failed` oder `Cancelled`; `Sent` und `Size` sind sein Fortschritt in
Bytes, `Error` der Grund des Fehlschlags und `Result` das `UploadedFile`, sobald er fertig ist.
`Subscribe` hört jede Änderung und antwortet mit einem `IDisposable`, wie
[`INetworkStatus`](Capabilities-de), damit eine Komponente es dort beendet, wo sie selbst endet.

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IUploads" src="src/eQuantic.UI.Primitives" -->

**Wo es fehlt.** Das Server-Rendering hat keinen Browser, aus dem gesendet werden könnte, und die
nativen Shells haben noch keinen Transport: Dort ist `IsAvailable` falsch, `FileUpload` zeichnet
dieselbe Fläche deaktiviert, und `Start` antwortet mit einem Upload, der bereits fehlgeschlagen ist und
das sagt. Der Browser aktiviert die Fläche, wenn die Seite in ihm läuft.

## Grenzen

- Eine Server-Instanz: Die Aufzeichnungen der Uploads leben in ihrem Speicher und neben den Bytes,
  also braucht ein Load Balancer, der die Teile eines Uploads an zwei Instanzen schickt, zuerst einen
  gemeinsamen Speicher.
- Eine Seite einer anderen Domain braucht außerdem eine CORS-Richtlinie der App, die die tus-Header
  freigibt, was das SDK nicht konfiguriert.
