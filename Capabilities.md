# Device capabilities

> 🌐 This page in: **English** · [Português](Capabilities-pt-BR) · [Español](Capabilities-es) · [Français](Capabilities-fr) · [Deutsch](Capabilities-de)

What the machine can do (camera, location, photos, biometrics, the network) as **services taken
through a constructor**, realized per host. A component asks for a capability and never learns which
target answered.

```csharp
public sealed class ScanShell(ICamera? camera, ILocation? location) : StatefulComponent
{
    private async void LocateAsync()
    {
        if (location is null) return;             // this host has none
        var here = await location.GetCurrentAsync();
    }
}
```

**Nullable, always.** A host that cannot do something registers nothing, so the service resolves to
`null` and the app shows the thing it already knows how to show. That is the framework's answer
everywhere: report the absence rather than pretend with a stub that fails later, at a worse moment.

| Capability | What it answers | Since |
|---|---|---|
| `IPhotoLibrary` | `GetPermissionAsync()`, `PickImageAsync()`, one picture the user chose | 0.2.0-preview.1 |
| `ICamera` | `StartPreviewAsync()` for an `ICameraSession`: a live texture, and its `Capture()` for a still | 0.2.0-preview.1 |
| `ILocation` | `GetCurrentAsync()`, and `Subscribe(…)` for the stream of changes | 0.2.0-preview.1 |
| `IBiometrics` | `IsAvailable`, `AuthenticateAsync(reason)`: Face ID / Touch ID / the platform's own | 0.2.0-preview.1 |
| `IMotionSensor` | `Subscribe(…)` for device motion readings | 0.2.0-preview.1 |
| `INetworkStatus` | `Current`, and `Subscribe(…)`: reachability and what carries it | 0.2.0-preview.1 |
| `ITextClipboard` | `ReadAsync()` / `Write(text)`, for a page's own Copy button and what a native field copies, cuts and pastes through. Every target, the phones included | 0.2.0-preview.1 |
| `IThemeController` | The light/dark switch. See [ServerIntegration](ServerIntegration) | 0.2.0-preview.1 |
| `IAppStorage` / `ISecretStore` | Durable preferences and secrets. See [Storage](Storage) | **0.2.0-preview.10** |
| `IClock` | `Every(interval, onTick)`: time itself, as something a component can subscribe to | **0.2.0-preview.31** |
| `IFrameTicker` | `OnFrame(tick)`: a callback before every frame, with its time and the delta — for what a style cannot express | **0.2.0-preview.46** |
| `IUiDispatcher` | `IsOnUiThread`, `Post(work)`: the thread a UI may be touched from, and the way onto it | **0.2.0-preview.46** |
| `IConsent` | `State`, `Grant()`, `Deny()`: the visitor's answer to non-essential tracking, the cookie the GTM installer gates on. See [Analytics](Analytics) | **0.2.0-preview.46** |
| `IDeepLinks` | `Launch`, `Subscribe(onOpened)`: the URLs this app is opened WITH. Photon | **0.2.0-preview.47** |
| `IFileDialogs` | `PickFile`, `PickFiles`, `PickFolder`, `PickSavePath`: asking a PERSON for a file. Desktop | **0.2.0-preview.47** |
| `IWorkspace` | `Reveal(path)`, `OpenFile(path)`: handing a FILE to the system. Desktop | **0.2.0-preview.49** |
| `IUrlLauncher` | `OpenUrlAsync(url)`, `CanOpen(url)`: handing a LINK to the system, by the schemes the app opens. Photon, the phones included | **0.2.0-preview.64** |
| `IServerEvents` | `Subscribe(topic, onEvent, onRefused)`, `Connection`, `OnConnectionChanged(…)`: what the server publishes to a typed topic, over one connection per page. Web. See [Server events](ServerEvents) | **0.2.0-preview.61** |
| `IPasskeys` | `IsAvailable`, `CreateAsync(options)`, `AuthenticateAsync(options)`: a passkey created and used with the relying party's Web Authentication JSON. Web. See [Passkeys](#passkeys) | **0.2.0-preview.65** |
| `IFilePicker` | `IsAvailable`, `PickFileAsync(filters)`, `PickFilesAsync(filters)`: asking a PERSON for files to read or send, answered as `PickedFile`s. Web and Windows. See [Choosing files](#choosing-files) | **0.2.0-preview.66** |
| `IFileSaver` | `IsAvailable`, `SaveTextAsync(name, text)`, `SaveBytesAsync(name, content)`: offering a PERSON a file the page made, to keep. Web and desktop. See [Saving a file the page made](#saving-a-file-the-page-made) | **0.2.0-preview.68** |
| `IUploads` | `IsAvailable`, `Start(file, policy)`: sending a `PickedFile` to the app's own server under an `UploadPolicy`, answered as an `Upload` to follow, pause or cancel. Web. See [Uploads](Uploads) | **0.2.0-preview.66** |
| `IFrameHost` | `IsFramed`, `Post(kind, data)`, `Subscribe(onMessage)`: the page that frames this one, heard and told only from the origins the app allows, which alone may frame the app's pages, with the Content-Security-Policy on or off (`http` only on the loopback outside Development). Web. See [Components](LayoutLinksAndOverlays#talking-to-the-framed-page) | **0.2.0-preview.76** |
| `IAppLifecycle` | `Current`, `Subscribe(onChanged)`: whether the app is in front, in view, out of view or stopped. Every target. See [When the app leaves view](#when-the-app-leaves-view) | **0.3.0-preview.1** |
| `IMaps` | `IsAvailable`, `SearchAsync(query)`, `ShowAsync(latitude, longitude, label)`: a place opened in the person's map, the link composed by each shell. Photon. See [A place in the person's map](#a-place-in-the-persons-map) | **0.3.0-preview.2** |

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="interface IClock" src="src/eQuantic.UI.Primitives" -->

### The thread a UI may be touched from

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IUiDispatcher" src="src/eQuantic.UI.Primitives" -->

A screen is built, laid out and drawn on ONE thread — the platform's main thread on every native
target, and the only thread there is in a browser. Everything else an app does happens elsewhere: a
scanner walking a disk, a download, a database read. When one of those finishes it wants to show
what it found, and `SetState` is how.

A component's fields changed from another thread while the render thread reads that very tree are a
data race with no error message: a frame drawn from half-old state, a collection enumerated while it
grows, a crash that reproduces once a week.

**Nothing to opt into.** `SetState` asks `IUiDispatcher` first. Off the UI thread the whole
mutation is posted and runs at the top of the next frame, before anything is built; on it, inline.
Where there is no other thread there is nothing to marshal, and the honest answer is that the
capability reports itself already on the UI thread — the browser has one thread, and a server
renders a request on the thread that asked.

**And the line it does not cross.** The dispatcher makes safe the state that travels through
`SetState`. Shared state a worker thread touches OUTSIDE it is still the app's own to guard — a
model the app prunes on a background thread, a collection a task appends to. An app that read this
capability as "threading is handled now" and deleted its own guard would be deleting the only thing
standing between the render pass and a tree being modified under it. What the dispatcher does give
that guard is a guarantee worth having: the `SetState` that RAISES a flag runs inline when it comes
from the UI thread, so the flag is already up before the work starts.

### The frame clock

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IFrameTicker" src="src/eQuantic.UI.Primitives" -->

`IClock` is deliberately periodic — hundreds of milliseconds and up — and its own fence says why
per-frame animation was not offered through it. `IFrameTicker` is that other contract: a callback
before every frame, carrying the frame's time and the delta since the subscriber's last one, on the
UI thread and before the tree is built, so a `SetState` inside a tick is what that very frame draws.

```csharp
protected override void OnMount() =>
    _ticking = Ticker.OnFrame(tick => SetState(() => _phase += tick.DeltaMs / 1000f));

protected override void OnUnmount() => _ticking?.Dispose();
```

A subscription KEEPS FRAMES FLOWING, which is the point and also the cost: dispose when the motion
stops. On a server there are no frames, so subscribing succeeds and never fires.

**Most motion needs none of this.** A style change glides on its own (see
[Photon](Photon#motion-that-means-what-it-says)); the ticker is for what a style cannot express —
physics, a simulation, geometry recomputed every frame from data that never stops.

#### The time of a tick

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct FrameTick(double TimeMs" src="src/eQuantic.UI.Primitives" -->

`tick.TimeMs` is the host's frame clock, a `double` of milliseconds, as precise after days as in the first minute. Each
host starts it at a moment of its own, so a component reads the difference between two ticks: keep the time as a `double`
and narrow the difference.

### When the app leaves view

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface IAppLifecycle" src="src/eQuantic.UI.Primitives" -->

`IAppLifecycle` says where the app stands with the person using it, and every change of it. Its
`Current` is an `AppLifecycleState`, the five states of Flutter's `WidgetsBindingObserver`, in
Flutter's order:

- `Resumed`: in view, in front and taking input.
- `Inactive`: in view without the focus. Another window has it, or a prompt is over the app.
- `Hidden`: out of view. The window is minimized or the tab is in the background.
- `Paused`: stopped in the background, where a phone may end the process without another word.
- `Detached`: no view at all, before the first one shows and after the last one closes.

A change passes through every state between where the app was and where it is: a window minimized
while it had the focus is heard as `Inactive`, then `Hidden`, and comes back as `Inactive`, then
`Resumed`. So a component acts on the one state it cares about. A clock nobody sees stops at
`Hidden` and starts again in view:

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

Each target reads the state from its own facts. The web reads the page's visibility, the window's
focus, the page frozen or kept in the back-forward cache, and its unload. Windows reads the window
being shown, minimized, activated and destroyed. Android reads the activity being started, resumed,
paused, stopped and destroyed. Server rendering answers `Resumed` and hears nothing, since the
markup is rendered to be seen.

One step past Flutter: an app that starts out of view enters the state it is in. Flutter walks up
from `detached` and says `resumed` first, and a component that starts its work on `resumed` would
start it for a screen nobody saw.

The dashboard sample's `/clock` screen counts only the seconds the page was in view.

### The Mac and the iPhone report it too

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class AppleSceneLifecycle" src="src/eQuantic.UI.Native.Shell.Apple" -->

Nothing to write: on a Mac and on an iPhone `IAppLifecycle` resolves as it does everywhere else, and the
`LiveCounter` above stops its clock under a minimized window and in a phone's background. Each shell reads what its
platform says.

**On the Mac**, four facts read together: the application active or not, hidden (⌘H) or not, the window
miniaturized or not, and the window covered by another or not. The window is `Hidden` while it is miniaturized, its
application hidden or the window covered, even with the application active, since a clock nobody can see should stop.
It is `Resumed` while the application is active and the window in view, and `Inactive` in view without the focus:
another application in front, or beside it. Closing the window or quitting is `Detached`, and nothing is said after.

**On the iPhone**, the scene's callbacks. A scene that becomes active is `Resumed`. One about to lose the focus (a
call, the app switcher, the way home) is `Inactive`, one that enters the background is `Paused`, heard through
`Hidden`, and one coming back is `Inactive` until it is active again. Sent home and opened again, the app is heard
`Inactive`, `Hidden`, `Paused`, then `Hidden`, `Inactive`, `Resumed`. The system may end a scene in the background and
connect another when the person returns, and only the newest scene speaks: the old one's end is never heard as the
app stopping under a screen that is in front.

### A link into the app

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IDeepLinks" src="src/eQuantic.UI.Primitives" -->

A licence e-mail's `acme://activate?key=…`, a link back from a browser sign-in, a colleague pasting
a link to one screen. Declaring the scheme is `builder.Bundle.UrlScheme("acme")` (see
[Photon](Photon#saying-what-the-system-reads-about-your-app)); `IDeepLinks` is the app READING what
it was opened with. Without both halves a deep link opens the app at its front door and drops what
it was carrying, which to the person who clicked it looks exactly like a broken link.

```csharp
protected override void OnMount()
{
    if (Links.Launch is { } opened) Activate(opened);   // what STARTED this app
    _link = Links.Subscribe(Activate);                  // and every one from now on
}

protected override void OnUnmount() => _link?.Dispose();
```

**Do both, and here is why.** `Launch` is not readable in a constructor on macOS — measured rather
than assumed. The launch URL arrives as an AppleEvent, AppleEvents are delivered BY the run loop,
and the run loop starts after the first tree is built, so a cold launch reaches a SUBSCRIBER and
finds the property still null a moment earlier. The subscription is what catches a cold launch; the
property is for asking later, on a screen built after. An app that does both is right everywhere.

`Launch` is not replayed to a subscriber, so an app that does both acts once. A URL the app does not
RECOGNISE is still delivered — deciding what an unknown host means is the app's, and swallowing it
would decide on the app's behalf and leave no evidence. A string that is not a URL is dropped.

**On a phone** (*Since 0.2.0-preview.63*) the same two lines work, and the same
`builder.Bundle.UrlScheme("acme")` is the whole declaration: the build writes the URL type an iPhone
reads and the link filter Android matches, and nobody opens an `Info.plist` or a manifest.

- A phone hands the link over WITH the launch, so there `Launch` is already set when the first tree
  is built, and it is exact: an app opened from its icon answers `null`, and a link tapped an hour
  later is heard by a subscriber and does not become it.
- A link opened while the app runs reaches the running app. On Android an app that declares a scheme
  is a single task, so the system hands it the link instead of starting a second copy over it, and
  only a link on a scheme the app declared is delivered, whoever sent it.
- These are the app's own schemes. An `https` link that opens the app with no question asked
  (Universal Links, App Links) needs the site's word as well, and is
  [not there yet](https://github.com/eQuantic/equantic-ui/issues/873).

Photon only: on the web a deep link is the address bar and the router already owns it.

### Choosing files

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IFilePicker" src="src/eQuantic.UI.Primitives" -->

`IFilePicker` asks a person for files to read or to send, and a `DropTarget` takes the ones dropped
onto an area. Both answer with `PickedFile`: a name, a MIME type, a size and the content, **never a
path**. A browser hands a page the content and not where it lives, and a phone's picker answers with
a scoped address, so a path is a promise only a desktop can keep. When the path IS the point, opening
a document to edit it in place, the desktop's [`IFileDialogs`](#asking-a-person-for-a-file) is the
door.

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

Ask from a press handler. A browser opens its picker only in answer to a person's gesture, so a call
from a timer, or after awaiting something else, is refused, and the answer is the same as a cancel:
`null` from `PickFileAsync`, an empty list from `PickFilesAsync`.

The filters are what the picker offers first, and a browser lets the person widen them, so check what
arrives where it is received. Choosing a file reads none of it: `ReadAllBytesAsync` and
`ReadAllTextAsync` (UTF-8) read the whole content, which is for a file small enough to hold, a
spreadsheet to import or a picture to preview.

A `DropTarget` is layout-transparent: the child is the area and draws everything, and
`onDragOverChanged` says when files are carried over it, so the area can invite the drop. Only files
count, and a disabled area (`enabled: false`) refuses the drop rather than let it fall through. Once a
page has shown a drop area, a file let go outside every area is refused instead of opened over the
page. Dropping is a pointer's gesture, so keep a button beside the area: it is what a keyboard and a
screen reader reach.

To send what was chosen to the app's own server, in parts it can resume, see [Uploads](Uploads): the
`FileUpload` component is the area, the button and the progress in one.

Web and Windows (*Since 0.2.0-preview.80*). macOS follows in [#1216](https://github.com/eQuantic/equantic-ui/issues/1216) and the phones in
[#782](https://github.com/eQuantic/equantic-ui/issues/782): until then the picker resolves to `null` there, and a drop area draws its child and
takes nothing.

### Saving a file the page made

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="interface IFileSaver" src="src/eQuantic.UI.Primitives" -->

`IFileSaver` is the other direction: a file the page MADE, handed to the person to keep. Recovery
codes shown once, a report exported from a table, a drawing: the content exists only in the page, so
no address could serve it afterwards. The page gives a name and the content, as text or as bytes, and
each target does what saving means there.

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

- **The browser** downloads it: the content becomes a file of that name, saved the way the browser
  saves every download. Offer it from a press handler, before awaiting anything else: a browser
  decides what a click may do from the gesture still in progress.
- **A desktop** (macOS, Windows) opens its save panel on the name, filtered to its extension, and
  writes the file where the person chose.
- **The media type** comes from the name: `codes.txt` is `text/plain`, `report.csv` is `text/csv`,
  and a kind the SDK does not know is bytes. Pass `mimeType` only to say what the name cannot.

The answer is a `FileSaveOutcome`, what the target honestly knows: `Saved` when the file was written
where the person chose, `Cancelled` when the person closed the panel, and `Offered` from the browser,
which tells a page nothing about where a download went or whether the person kept it.

The phones save through their export picker, which [#782](https://github.com/eQuantic/equantic-ui/issues/782) realizes. Until then no phone shell
registers one, so a component that requires it fails with the sentence naming the capability, and one
that takes `IFileSaver?` gets `null`. A server render has no person to offer a file to, so a call
there throws with that reason ([Rendering on the server](#rendering-on-the-server)).

### Asking a person for a file

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IFileDialogs" src="src/eQuantic.UI.Primitives" -->

The one way a sandboxed app touches anything it was not given, and the reason
`PhotonEntitlements.UserSelectedFiles` exists.

```csharp
var folder = await Dialogs.PickFolder("Choose a folder to scan");
var report = await Dialogs.PickSavePath("report.csv",
    filters: [new FileFilter("Spreadsheets", "csv")]);
```

Null means the person CANCELLED, which is an ordinary answer rather than an exception: someone
closing a dialog has not failed at anything, and an app that must catch to find out is an app that
will forget to. `PickFiles` answers with an empty list for the same reason — a caller about to loop
should not have to ask twice.

Call from anywhere. The panels are modal and main-thread-only, and the realization marshals through
`IUiDispatcher` itself, because a panel opened from a worker thread does not open at all — it simply
never appears, with nothing logged.

**A path is good for THIS RUN.** In a sandboxed app the permission a person granted by choosing a
file does not survive a relaunch; that needs a security-scoped bookmark, which is a different
currency and is not offered yet. An app that stores the path and reads it next launch is refused
with no explanation. Desktop only: a phone's picker answers with a scoped URL and not a path.

### Handing a file to the system

*Since **0.2.0-preview.49***  <!-- eq:since 0.2.0-preview.49 symbol="interface IWorkspace" src="src/eQuantic.UI.Primitives" -->

The other half of `IFileDialogs`: that one asks a person for a path, this one hands a path back to
the system. What a disk scanner does after it found the offender, what an app does with the report it
just wrote and the person wants in their spreadsheet.

```csharp
Workspace.Reveal(folder);                    // show where it IS, selected, not opened
Workspace.OpenFile(reportPath);              // hand it to whatever owns that kind of file
```

Each answers whether the system took it. `false` is an ordinary answer and not an exception: a path
can vanish between a scan and a click. The line is WHO was wrong: the system declining something
that could have been asked is `false`; a relative path, which no system could have been handed, is
the caller's mistake and throws. `Reveal` shows a file or folder selected in the file browser without
opening it; `OpenFile` takes a FILE and hands it to what owns its kind. Desktop only, for the same
reason as the dialogs: a phone has a share sheet and a document provider, which are not these.

### Opening a link

*Since **0.2.0-preview.64***  <!-- eq:since 0.2.0-preview.64 symbol="interface IUrlLauncher" src="src/eQuantic.UI.Primitives" -->

A link is handed to the system the same way on a desktop and on a phone: a settings screen linking to
its own privacy page, a "Contact support" button, a shop's address opened in the person's map.

```csharp
await Links.OpenUrlAsync(new Uri("https://acme.example/privacy"));   // a browser
await Links.OpenUrlAsync(new Uri("mailto:support@acme.example"));    // the mail app, once Program.cs opens mailto
if (Links.CanOpen(acmeLink)) …                                       // a QUESTION: no dialog, no side effect
```

Each answers whether the system took it, and `false` is an ordinary answer: a scheme can have nothing
behind it on this machine. A relative URL, which no system could have been handed, is the caller's
mistake and throws. Opening is asynchronous because an iPhone says whether it opened the link in a
callback, later; a desktop and Android answer at once, and the task is already done.

Every Photon shell realizes it. The browser registers none: a link there is an anchor, and the
browser already routes it. It is a contract of its own, apart from `IWorkspace`, because a contract
that also reveals a file in a file browser is one a phone could never register.

#### Which links it opens

*Since **0.2.0-preview.50***  <!-- eq:since 0.2.0-preview.50 symbol="class OpenUrlPolicy" src="src/eQuantic.UI.Primitives" -->

**A URL is handed over by scheme, and only the schemes your app opens.** Handing a URL to the
operating system hands it to whatever claims its scheme: `https` reaches a browser, which is what
"open this link" means; `file` launches what the path names; other schemes open sessions or run
whichever app registered them. A link that arrived in content — a feed item, a value a server
answered with — must never get to choose among those, so every realization consults one
`OpenUrlPolicy` before the platform. By default it hands over `http`, `https`, and every scheme the
app declared it answers to with `builder.Bundle.UrlScheme(…)` — the SDK knows those, so nobody says
them twice. Anything else is a line in `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto: — a "Contact support" button
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // another app's, or the system's, by name
```

A refused URL answers `false`, exactly as the system does for a scheme nothing claims, and the
realization logs the scheme and the one line that would open it — not an exception, because the
policy exists for URLs the app did not write, and a hostile link has to be something a click handler
can hand over without a `try/catch`. `CanOpen` applies the same policy, so a button gated by it
disappears for exactly the links `OpenUrlAsync` would refuse. `file` cannot be opted in: a file has typed
doors, `OpenFile` and `Reveal`, which check that the path exists and never launch a folder. An app
with its own rules registers its own `OpenUrlPolicy` before `Build()`, and the builder's steps aside.

#### On a phone

A phone answers `CanOpen` only for the schemes the app's manifest says it may ask about:
`LSApplicationQueriesSchemes` on iOS, and `queries` on Android 11 and later, where an app that lists
nothing is told that nothing opens even an `https` link. The build writes both from the same
`builder.Workspace.Opens…` lines the policy is built from (with the web's two schemes on Android), so
the question tells the truth and nobody opens an `Info.plist` or a manifest. That is also why a
scheme opened there is a constant: one built at run time cannot reach a manifest written at build
time, and the build stops at that line ([`EQ3007`](Diagnostics)). An app that registers its own
`OpenUrlPolicy` has its `Allowing(…)` lines read the same way.

What each one opens:

- `tel:` the phone's dialer, with the number in it. The person places the call.
- `sms:` the messages app, and `mailto:` the mail app.
- A place, as a map link: `https://maps.apple.com/?q=…` opens Maps on an iPhone, and `geo:0,0?q=…`
  (with `Opens("geo")`) the map app on Android. One call opens a place on every system:
  [a place in the person's map](#a-place-in-the-persons-map).

The iOS simulator has no Phone and no Mail app, so there `tel:` and `mailto:` answer `false`.

#### A place in the person's map

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IMaps" src="src/eQuantic.UI.Primitives" -->

A shop's address or a meeting point opens in the person's map with one call, and each shell
composes the link its system's map answers: `maps.apple.com` on a Mac and an iPhone, `geo:` on
Android, `bingmaps:` on Windows. The app states the place and never learns which link a system wants.

```csharp
await Maps.SearchAsync("Praça do Comércio, Lisboa");        // the map searches for it
await Maps.ShowAsync(38.7077, -9.1365, "Café da Baixa");    // a point, named
if (Maps.IsAvailable) …                                     // a QUESTION: nothing opens
```

Each answers whether the system took it. Where the system's map app is missing, as on a Windows
without Maps or an Android phone with no map app, the same place opens on a map's web page (Bing Maps
on Windows, Google Maps on Android), and `false` means that nothing on the device opens either. A
blank search and coordinates that are no point on Earth are the caller's mistake and throw.
Coordinates are written with a point for the decimals, whatever the person's culture writes.

Nothing is declared in `Program.cs`. The app's `OpenUrlPolicy` judges the links the app hands over,
which can come from content, and these the shell composes from the place, so the policy is not asked.
On Android the build lists `geo` in every app's `queries`, so `IsAvailable` tells the truth.

Every Photon shell registers `IMaps`. The browser registers one that is unavailable, so a page that takes it
constructs there and shows its own link to a map's web page.

### Passkeys

*Since **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="interface IPasskeys" src="src/eQuantic.UI.Primitives" -->

A passkey is a key pair the device keeps for one relying party: created once, then used to sign that
relying party's challenge, so a person signs in with the device's own lock and no password.
`IPasskeys` creates one and signs with one. The relying party, your server, writes the options and
verifies the answer.

```csharp
[Page("/sign-in")]
public sealed class SignInPage(IPasskeys? passkeys = null) : StatefulComponent
{
    private string? _options;
    private string _said = "";

    // Asked for when the screen opens, so the press can start the ceremony at once.
    protected override void OnMount() => _ = Prepare();

    [ServerAction]
    public Task<string> BeginSignIn() => RelyingParty.RequestOptionsAsync();   // your Web Authentication library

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
        var result = await passkeys.AuthenticateAsync(options);   // the first thing the press does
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

**The relying party's JSON, in and out.** The options are the W3C Web Authentication JSON your
server's library writes (fido2-net-lib in .NET, SimpleWebAuthn, py_webauthn), alone or under a
`publicKey` member, and `Credential` is the JSON it verifies (`RegistrationResponseJSON` from
`CreateAsync`, `AuthenticationResponseJSON` from `AuthenticateAsync`). The component hands text across
both ways, and never meets a field, a base64url string or an `ArrayBuffer`.

**Ask for the options when the screen opens.** Safari runs a ceremony only inside the person's
gesture, and a server action awaited between the press and the call can spend it. Safari then
refuses the way it refuses a person who backed out, so the page reads `Cancelled`. Ask when the
screen opens, start the ceremony first thing in the press, and ask again after each ceremony, since a
challenge is good for one. It is also good for a while only: a screen that keeps its options while it
sits idle renews them on a clock (`IClock`), inside the lifetime its relying party gives a challenge,
and starts no ceremony with options older than that, because the server would refuse the answer and a
passkey created for it would stay on the device with nothing recording it. The dashboard sample's
`/passkeys` page does both.

| Outcome | What happened |
|---|---|
| `Succeeded` | `Credential` carries the JSON for the server to verify |
| `Cancelled` | The person backed out, or the ceremony lapsed (Web Authentication reports both alike, on purpose), or in Safari a spent gesture |
| `AlreadyRegistered` | A creation the device refused because it holds a passkey the options excluded: let the person sign in with it |
| `Failed` | Any other refusal: options that are not the JSON, a relying party that does not match the page's address |
| `Unavailable` | This host cannot run a ceremony. It is the outcome's zero, so a result nobody filled in never reads as a sign-in |

A cancellation token passed to either call aborts the ceremony, which then answers `Cancelled`.

**Where it runs.** The browser, in a secure context: an https page, or localhost while developing.
Outside one `IsAvailable` is `false`. The server render receives an absent one, and the native shells
none yet: Apple, Android and Windows realize it in
[#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) and
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020).

**Verifying is the server's.** The device creates and signs, and nothing in the SDK checks a
signature or an attestation. The dashboard sample's `/passkeys` page shows the round trip with a
relying party that only checks that its challenge came back, and says so on the page.

#### On Windows

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class WindowsPasskeys" src="src/eQuantic.UI.Native.Shell.Windows" -->

A Photon app on Windows creates and uses a passkey through the prompt the system draws, which reaches
Windows Hello, a security key and a phone, as a browser on the same PC does ([#1020](https://github.com/eQuantic/equantic-ui/issues/1020)). The page is
the same one: the relying party's JSON in, its JSON out, and the same outcomes.

- **The options name their relying party**: a creation's `rp.id` and a sign-in's `rpId`. A browser
  takes the page's domain when they are left out; a desktop app has no page, so options without one
  end in `Failed`. A relying party's library writes it when it is told its domain.
- **The origin is the relying party's own.** The client data the authenticator signs carries
  `https://` and the relying party's id as its origin, which is what the server's library is told to
  expect.
- **The window keeps drawing.** The ceremony runs on a thread of its own, its prompt owned by the
  app's window.

## Answers that do not hold still

`ILocation`, `IMotionSensor` and `INetworkStatus` are the ones whose answer CHANGES, so they hand
back an `IDisposable` from `Subscribe` rather than a value. Dispose it when the component goes away,
or the subscription outlives what it was updating.

`IClock` is the one whose answer is nothing BUT change, and it is what a screen that advances itself
needs: a carousel, a live counter, a status that polls. Everything else here reacts to
something a person did.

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

The pair is the contract: `OnMount` subscribes, `OnUnmount` disposes, and without the second half
every navigation leaves a timer running against a component nobody can see. On a SERVER the clock
never ticks, which is the right answer rather than a missing one: a server renders one frame, so the
first paint is the state the component was built with and the ticking starts at hydration. A phone
that spent ten minutes in a pocket comes back to ONE tick, never to six hundred.

It is a PERIODIC clock and not a frame clock, deliberately. What moves every frame takes the
[frame clock](#the-frame-clock), `IFrameTicker`, and most motion takes neither: a style's
`Transition` glides it.

`INetworkStatus` reports **reachability as the platform sees it**, not a promise a specific host will
answer. An app showing a stale "online" is worse than one that says nothing.

## Permissions

`PermissionState` has four answers, and the third is the one apps forget:

- `NotDetermined`: never asked. Asking shows the system prompt.
- `Granted`.
- `Denied`: refused, and **asking again does nothing**. Only the system's settings can change it, so
  a button that re-asks is a button that does nothing; send them to settings instead.
- The platform may also report a restriction the user cannot lift at all.

On native, the strings the OS shows at the prompt come from the builder, in `Program.cs`:

```csharp
builder.Capabilities.UseCamera("Scan a barcode to add an item.");
```

The build reads those into the platform's manifest (`Info.plist`, the Android manifest), so the
reason a user reads is stated once, in the app. It has to be a constant.

> **Crosses by NAME, never by ordinal.** The manifest matches the capability's string. By ordinal,
> a value inserted into the middle of an enum would turn Location into Motion in a shipped manifest:
> the build green, and the app asking for the wrong permission.

### The network's state asks nobody

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

`INetworkStatus` needs a permission on Android, which grants it when the app is installed and shows it to nobody. So its
method takes no reason:

```csharp
builder.Capabilities.UseNetworkStatus();   // no reason: nobody is ever shown one
```

Without the line, Android refuses the first read of the network's state. An iPhone, a Mac and Windows ask for nothing, and
the line changes nothing there.

### A capability waits for its API

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

A capability is declared only when an API of the SDK uses it. `Microphone`, `PhotoLibraryAdd`, `Contacts` and
`Notifications` have none yet, so `builder.Capabilities.Use(DeviceCapability.Contacts, …)` fails the build with
[`EQ3008`](Diagnostics), naming the capability: App Review and Google Play both reject an app that asks for a
permission it does not use. Each comes back with its API.

An app whose own platform code uses one of them states each platform's permission itself: Apple's sentence with
`builder.Bundle.Key("NSMicrophoneUsageDescription", "…")`, and Android's with .NET for Android's
attribute, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`.

## Which shell answers

A component never asks which target it is on. Someone choosing targets still needs to know what each
one hands over, so this is the answer per contract, for the native shells:

<!-- eq:shell-realizations -->
| Contract | macOS | iOS | Android | Windows |
|---|---|---|---|---|
| `IPhotoLibrary` | ✓ | ✓ | ✓ | ✓ |
| `ICamera` | ✓ | ✓ | ✓ | unavailable |
| `ILocation` | ✓ | ✓ | ✓ | unavailable |
| `IBiometrics` | ✓ | ✓ | ✓ | unavailable |
| `IMotionSensor` | ✓ | ✓ | ✓ | unavailable |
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

- **✓**: the shell has a realization. Whether THIS machine has the hardware is still the contract's
  own answer: `IMotionSensor.IsAvailable` is `false` on a Mac, which has the API and no sensor.
- **unavailable**: the shell registers an object whose `IsAvailable` is always `false`, so a page
  written for a phone still constructs there and shows its "not on this device" branch.
- **`null`**: the shell registers nothing, and the service resolves to `null`. `IFileDialogs` and
  `IWorkspace` are desktop contracts, and this is their answer on a phone.

`IPasskeys` has no row: no native shell realizes it yet, so it resolves to `null` on each of them
until [#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) and
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020). And `IFileSaver` is `null` on the phones until [#782](https://github.com/eQuantic/equantic-ui/issues/782) realizes their export picker.

The browser is [the next section](#the-web).

### The camera on a phone

`ICamera` answers on Android as it does on iOS (*Since 0.2.0-preview.62*).

```csharp
public sealed class ScanPage(ICamera? camera) : StatefulComponent
{
    private ICameraSession? _session;

    private async void StartAsync()
    {
        if (camera is null) return;
        var session = await camera.StartPreviewAsync();   // prompts while the system still does, null when refused
        SetState(() => _session = session);
    }

    public override VisualNode Build(ComponentContext context) =>
        CameraPreview(_session, 320, 320, cornerRadius: new CornerRadii(24), label: "Scanner");
}
```

- **The permission is inside `StartPreviewAsync`.** It shows the system prompt whenever the system
  still shows one, and answers `null` when the person refuses. `Permission` reads `Denied` only when
  asking again would show nothing, which is what the word means on every target: on iOS that is the
  first refusal, and on Android 11 and later it is the second, so after one refusal there it still
  reads `NotDetermined` and a second ask prompts. Android itself only says "granted" or "not": the
  shell remembers the last answer, which is what tells a permission never asked for from one refused
  for good.
- **Frames arrive as pixels**, upright for the way the device is held. The preview is an ordinary
  node: it clips, takes a corner radius and sits under whatever is drawn over it.
- **`Capture()`** returns the frame on screen as an encoded still (`image/jpeg` on Android).
- **The camera closes when the app leaves the screen** and opens again when it comes back, in the
  same session. An app that is only paused and still in view, beside another window or under a
  system prompt, keeps its preview.

## The web

The browser realizes what it honestly can (photos and [files](#choosing-files) through a file input,
camera and location and network through their web APIs, a [passkey](#passkeys) through Web Authentication in a secure
context) and registers the rest as **unavailable rather than absent**, so a page that takes one still
receives an object and shows its fallback instead of failing to construct.

A page takes what it needs through its constructor on every target:

```csharp
public sealed class ProfilePage(IPhotoLibrary photos) : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) =>
        photos.IsAvailable ? Button(child: "Choose a picture", onPressed: Pick) : Text("No library here");
}
```

Natively `ActivatorUtilities` resolves it. In the browser the transpiled constructor resolves it
itself, by the interface's NAME: a C# type does not exist at run time there, but `IPhotoLibrary` as
a string does, and both sides agree on it.

Whichever constructor form declares it: a section written with a primary constructor,
`PairLoop(IClock clock)`, resolves its clock as one written out in full does.

Nobody passes it, either. The dependency leaves the emitted constructor, so it also leaves the
CALL SITE and the generated factory: `Quark(mood, size)` is the whole signature a caller sees, and
`new Quark(clock, mood, size)` in C# drops the clock on the way out rather than sliding every
argument after it one place along. The rule is asked of the model, not guessed from a name: a
constructor parameter whose type is an INTERFACE is a dependency, everything else is data the caller
passes. A component takes what it draws (a label, a variant, a callback) and none of those is ever
an interface. (`IReadOnlyList<T>` and `IEnumerable<T>` are data, explicitly.)

### An interface that is a value

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

A component also takes values written against an interface: the rule a field's edits pass through, the way a row
draws its mark. Only the interface can say it is one, so it does, with `[NotAService]`:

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

`PersonRow(name, new Initials())` hands it over, in C#, in the factory and in the browser. The interfaces of the SDK
that a component is handed, `ITextInputFormatter` among them, carry the mark already. One that extends a marked
interface says it again for itself.

The container builds a page, so it hands one the `IRowMark` the app registers, as it hands it a service. A component
that draws the page passes it one instead.

### A class of your own for a capability

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CapabilityRegistrations" src="src/eQuantic.UI.Compiler" -->

The class you register for an interface of the SDK answers it everywhere: on the server, on Photon and in the browser.

```csharp
builder.Services.AddSingleton<IAnalytics, LoggedAnalytics>();

public sealed class LoggedAnalytics : IAnalytics
{
    public void Track(string eventName, Dictionary<string, object?>? data = null) => Console.WriteLine(eventName);
}
```

A page that takes `IAnalytics` gets `LoggedAnalytics`, and so does a component of the library that asks for a capability by
itself: `CookieConsent` reads the `IConsent` you register, `FileUpload` the `IFilePicker` and the `IUploads`, `Markdown` the
`ITextClipboard`. The lifetime is the one you write, and the order beside `AddUI()` does not matter with `AddSingleton`,
`AddScoped` or `AddTransient`.

**An answer for the server alone** is a class marked `[ServerOnly]`. The browser then answers with its own class, as if you had
registered nothing:

```csharp
[ServerOnly]
public sealed class SessionStorage(IHttpContextAccessor requests) : IAppStorage { … }
```

A class with no mark crosses to the browser, so one that reads a file or takes the request fails the build, and the message names
the mark. So does a registration whose class the build cannot tell, [`EQ2116`](Diagnostics#eq2116--an-apps-own-service-in-the-browser):
two classes for one capability, a package's beside one of yours included, or a class handed by a factory or an instance. Register the class itself.

What the build reads is `AddSingleton`, `AddScoped`, `AddTransient` and their `TryAdd` forms, in your sources. A `TryAdd` counts
where the build can tell it runs before `AddUI()`, and a factory that says nothing but the interface leaves the browser's own
class answering.

## A component in the middle of a tree

*Since **0.2.0-preview.18***  <!-- eq:since 0.2.0-preview.18 symbol="class CapabilityScope" -->

```csharp
public sealed class CopyButton : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        context.GetService<ITextClipboard>() is { } clipboard
            ? IconButton(Icons.Copy, "Copy", onPressed: () => clipboard.Write(_code))
            : new Box();   // no clipboard here, so draw nothing rather than a dead button
}
```

Constructor injection stays the better answer where it fits: explicit, testable, readable in the
signature. But it only reaches the PAGE. Without this, everything below has to be handed the same
thing by hand: a card with a Copy button needs an `ITextClipboard`, so the article above it carries
one it never uses, and the section above that carries it too. A component that gains a need forces
an edit in every ancestor between it and the page.

`context.GetService<T>()` answers null when the target does not have the capability, which is the
answer every capability's caller has to handle anyway.

Where it resolves FROM is the host's business: SSR uses the REQUEST's container (so a scoped
registration works and a page's own registrations win), the browser uses its own, which a page
downloads only when it asks for one, and a Photon app uses the shell's. The component asks the same
question everywhere.

## Where there is no context

*Since **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="protected T? GetService<T>()" src="src/eQuantic.UI.Primitives/Nodes/UiComponent.cs" -->

```csharp
public sealed class PairLoop : StatefulComponent
{
    private IDisposable? _tick;

    protected override void OnMount() =>
        _tick = GetService<IClock>()?.Every(Beat, () => SetState(() => _step++));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

`OnMount` is where a subscription belongs. It runs once, on the instance the reconciler keeps, and
it pairs with `OnUnmount`, which is what stops a navigated away page ticking forever. It receives no
`ComponentContext`, which is why the component has an accessor of its own, and the subscription
stays out of `Build`, the one method the framework calls repeatedly.

The accessor on the component answers exactly what `context.GetService<T>()` answers, from anywhere
in the component: a lifecycle hook, an event handler, `Build` itself.

## What a missing capability does

*Since **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static T Require<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

The C# already says it, so the framework reads it rather than asking again:

| Written | On a target that has it | On a target that does not |
|---|---|---|
| `IClock clock` | the capability | an error naming the capability and the component |
| `IClock? clock` | the capability | `null`, for the component to handle |

A non nullable parameter is the component promising it cannot work without one, so a `null` handed
to it fails later, inside code that never mentions capabilities, on the one target where the screen
is broken. The message names which capability, which component, and both ways out: register it with
the host, or declare the parameter nullable. Both targets say it, or the browser would be the
lenient one and the bug would exist only there.

A file with nullable disabled gives no signal either way, so a missing capability there is `null`,
for the component to handle.

## Handing one over in a test

*Since **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static IDisposable With<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

```csharp
using var _ = CapabilityScope.With<IClock>(fake);

var owner = new ComponentBoundary().Owner();
owner.Build(new PairLoop(), new ComponentContext(theme), WindowSizeClass.Compact, rebuildAll: true);
owner.EndFrame();
```

One capability, over whatever is already in force, put back on dispose. Nesting composes. The
section mounts when the frame that built it ends, so its `OnMount` asks for the clock inside the
scope (*Since 0.2.0-preview.64*), and a test never calls `NotifyMounted`: only the tree's owner
does. The owner comes from `new ComponentBoundary().Owner()` (*Since 0.2.0-preview.68*), which hands it the error boundary every target builds through, so a build that throws is contained and reported as it is in the app.

## Rendering on the server

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class AbsentCapabilities" -->

The same page has to be **server-renderable**, and the server has no camera. Every capability
resolves there to an ABSENT realization: it reports itself unavailable and hands back nothing.

Without it the page could not be constructed at all: no constructor the container could satisfy,
and the request would end in a 500. The one page that does something would be the one page a crawler
never sees, and the visitor would wait for JavaScript just to be told the page exists.

Absent, deliberately, and not simulated. There is no camera in a datacenter and the visitor's
`localStorage` is on the visitor's machine, so a server-side fake would be worse than the failure:
the page would render one thing, the browser would hydrate another, and the mismatch would be blamed
on the reconciler. The page takes the availability branch it already has to have, and the client
boot's real capability replaces the fallback on the first client render.

That holds for everything the page decides from the answer, attributes and text included. A button
written `Disabled = saver is not { IsAvailable: true }` is served disabled, and hydration keeps the
element the server wrote while giving it the browser's attributes and text: once the page runs where
a file can be saved, the button is enabled, with no second render to wait for.

`INetworkStatus` is the exception, and the exception is the point: reporting offline would bake the
offline banner into the markup every crawler and every first paint sees, for visitors who just
proved they are online by fetching the page. It answers online.

`IFileSaver` is the exception the other way: its absent saver reports `IsAvailable` as `false`
and THROWS when it is called, with the reason. A picker that chooses nothing draws as "nothing chosen
yet", which is true; a save that did nothing would tell the page the person has a file they never
received. A page that takes one still renders, since only a call fails, and a call belongs in a press
handler, which runs in the browser.

> Registered with `TryAdd`, so an app with a genuine server-side answer (a storage backed by the
> user's session) registers its own, marked `[ServerOnly]`, and wins.
