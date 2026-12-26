# Testing

> 🌐 This page in: **English** · [Português](Testing-pt-BR) · [Español](Testing-es) · [Français](Testing-fr) · [Deutsch](Testing-de)

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class ComponentTester" src="src/eQuantic.UI.Testing" -->

`eQuantic.UI.Testing` draws a component the way a browser receives it, with no browser, so your
tests can drive it and read what it shows. It works in an ordinary xUnit, NUnit or MSTest project:
there is no fixture to copy, and it depends on no test framework, so you assert with your own.

A test finds a control by the **name a screen reader announces**, the way a person who cannot see
the page finds it, and never by a class or a position in the markup. A test written that way keeps
passing while the layout changes, and fails when the label does.

## Set up

A test project references your app and the package:

```bash
dotnet new xunit -n MyApp.Tests
dotnet add MyApp.Tests package eQuantic.UI.Testing
dotnet add MyApp.Tests reference MyApp
```

## A stateless card

The component, in your app:

```csharp
public sealed class ProfileCard(string name, string role) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Card(Column(gap: Space.S2, children:
    [
        Text(name, TypeRole.Title, headingLevel: 2),
        Text(role, TypeRole.BodyM),
    ]));
}
```

The test:

```csharp
[Fact]
public void AStatelessCard()
{
    using var tester = new ComponentTester();

    tester.Pump(new ProfileCard("Ana Lima", "Engineer"));

    var name = tester.Find("Ana Lima");
    Assert.Equal(SemanticRole.StaticText, name.Role);
    Assert.Equal(2, name.HeadingLevel);
    Assert.Equal(["Ana Lima", "Engineer"], tester.Semantics.Select(stop => stop.Name));
}
```

## A stateful form

```csharp
public sealed class SignupForm : StatefulComponent
{
    private string _email = "";
    private string? _welcome;

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        TextInput(_email, email => SetState(() => _email = email), title: "Email"),
        Button("Sign up", onPressed: () => SetState(() => _welcome = $"Welcome, {_email}")),
        Text(_welcome ?? ""),
    ]);
}
```

```csharp
[Fact]
public void AStatefulForm()
{
    using var tester = new ComponentTester();
    tester.Pump(new SignupForm());

    tester.EnterText("Email", "ana@example.com");
    tester.Tap("Sign up");
    tester.Pump();

    Assert.Equal("ana@example.com", tester.Find(SemanticRole.TextField, "Email").Value);
    Assert.Equal(SemanticRole.StaticText, tester.Find("Welcome, ana@example.com").Role);
}
```

`Tap` and `EnterText` draw nothing: like a browser, the tester draws the next frame when you ask,
with `Pump()`. `HasScheduledFrame` tells you whether a `SetState` asked for one.

## A page that loads server data

```csharp
public interface IDownloads
{
    Task<long> CountAsync(CancellationToken cancellationToken);
}

[Page("/downloads")]
public sealed class DownloadsPage : StatelessComponent, IServerPrefetch
{
    private long _downloads;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _downloads = await services.GetRequiredService<IDownloads>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"Downloads: {_downloads:N0}");
}
```

```csharp
private sealed class FakeDownloads(long count) : IDownloads
{
    public Task<long> CountAsync(CancellationToken cancellationToken) => Task.FromResult(count);
}

[Fact]
public async Task APageThatLoadsServerData()
{
    var services = new ServiceCollection()
        .AddSingleton<IDownloads>(new FakeDownloads(675_617))
        .BuildServiceProvider();
    using var tester = new ComponentTester(culture: new CultureInfo("pt-BR"), services: services);

    await tester.PumpPageAsync(new DownloadsPage());

    Assert.Equal(SemanticRole.StaticText, tester.Find("Downloads: 675.617").Role);
}
```

`PumpPageAsync` asks every `IServerPrefetch` component the page reaches for its data, one at a time
and with the services you gave it, before it draws, and so does a component the data brings (one
card per row of a list the page loaded). A page still asking after five rounds fails the test,
naming what asked: the server would have drawn its defaults.

### A tap changes the page

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class LoadedData" src="src/eQuantic.UI.Web" -->

What a page loaded stays with it through the frames that follow, as it does in the browser, so a test goes
on from there:

```csharp
await tester.PumpPageAsync(new CatalogPage());

tester.Tap("Newest first");
tester.Pump();

Assert.Equal(SemanticRole.StaticText, tester.Find("beta: 20").Role);
```

A component that loads keeps its data while the page hands it the same arguments, wherever its `Key` moves it.
Without a `Key`, one handed what another of the page was loaded with shows that one's data. An argument the page
changes is the page's.

The browser cannot run a prefetch, so nothing is loaded for a component a tap adds. With a `Key` of its own it
draws its defaults, which is the case to test. With none, it shows the data of the component whose place it takes.

A component your test project declares, a stand-in, is not built by the SDK, so nothing says which of its members
the page hands it, and each one counts. When a stand-in makes a time or an id for itself, every new instance looks
like another component, and it keeps its data in its own place alone: give it a `Key`, so its place follows it.

## What a tester answers

| Member | What it is |
|---|---|
| `Pump(root)` | Mounts a component and draws its first frame. |
| `Pump()` | Draws the next frame: builds what a `SetState` marked. |
| `PumpPageAsync(page)` | Loads a page's server data, then draws its first frame. |
| `Tap(name)`, `Tap(role, name)` | Taps the control announced by that name. |
| `EnterText(name, text)` | Types into the text field announced by that name, replacing its text. |
| `Find(name)`, `Find(role, name)` | The one `Announcement` of that name. |
| `Semantics` | Everything a screen reader announces, in reading order. |
| `Html` | The markup of the current frame, as the server writes it. |
| `Css` | The atomic stylesheet the frame's markup is written against: the rule of every class it names, so a test reads what a component looks like. Since 0.2.0-preview.69. |
| `HasScheduledFrame` | Whether a `SetState` asked for a frame not yet drawn. |
| `Dispose()` | Takes the tree down, so every `OnUnmount` runs. |

An `Announcement` speaks the vocabulary's words: a `SemanticRole`, a name, a value, and whether it
is disabled, checked, selected, expanded or current, and its heading level. It never names an ARIA
attribute, so your test reads the same whatever the web writes for it.

When a name is announced by nothing, or by more than one stop, the call fails and lists everything
that **is** announced, which is the name to write.

A tester is constructed with what varies, each optional:

```csharp
new ComponentTester(
    theme: MaterialTheme.FromSeed(Color.FromRgb(0x67, 0x50, 0xA4)),  // eQuantic.UI.Material; the SDK's theme when omitted
    culture: new CultureInfo("pt-BR"),                   // the invariant culture when omitted
    width: 400,                                          // dp; 1280 when omitted
    density: Density.Compact,
    services: services);                                 // what a page's prefetch resolves
```

Without a culture, a test reads the same on every machine.

### The settings a component reads

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode mode = ThemeMode.Light" src="src/eQuantic.UI.Testing/ComponentTester.cs" -->

A component that reads the person's settings or the app's mode from its context is tested at each:

```csharp
new ComponentTester(
    reducedMotion: true,      // context.ReducedMotion; false when omitted
    mode: ThemeMode.Dark);    // context.AppMode; light when omitted
```

### Whether a button is on

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="aria-pressed" src="src/eQuantic.UI.Testing" -->

A button that toggles, a filter chip or a `Pressable` whose `selected` you state, says it through the
same `Selected` a tab or an option has: `true` when it is on, `false` when it is off, and `null` for a
button that toggles nothing, so a test never reads "off" on a plain button.

```csharp
public sealed class Filters : StatefulComponent
{
    private bool _income = true;

    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children:
    [
        Pressable(Text("Income"), () => SetState(() => _income = !_income), selected: _income),
        Button("Apply", onPressed: () => { }),
    ]);
}

[Fact]
public void AFilterThatIsOn()
{
    using var tester = new ComponentTester();
    tester.Pump(new Filters());
    Assert.True(tester.Find("Income").Selected);

    tester.Tap("Income");
    tester.Pump();

    Assert.False(tester.Find("Income").Selected);
    Assert.Null(tester.Find("Apply").Selected);
}
```

## How it draws

Each frame is drawn the way a live app draws one. The tester keeps the tree in the vocabulary's own
`BuildOwner`, so a stateful component placed inside a page keeps its state from one frame to the
next, `OnMount` runs once when the first frame ends, and a frame builds only what a `SetState`
marked. The frame is lowered by the same web realizer the server uses, so `Html` is the markup a
browser receives, and `Semantics` is read from the accessibility attributes in it, as the browser's
screen reader reads them. What the page hides is not announced: a subtree marked hidden, and the
arm of an `AdaptiveNode` the viewport's width does not show.

## What Photon lays out

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class PhotonTester" src="src/eQuantic.UI.Native.Testing" -->

When your app also ships through Photon, `eQuantic.UI.Native.Testing` answers the other question a
component answers twice: where each node lands and how its text breaks, as a native shell lays it
out, with no window and no GPU. It is a package of its own, so a test project for a web-only app
never restores the native engine.

```bash
dotnet add MyApp.Tests package eQuantic.UI.Native.Testing
```

The package is experimental, as [the native track](Photon#the-native-track-is-experimental-in-10)
is, so the test project says it means to use it, in its own project file:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

The same card, measured at a desktop's width and at a phone's:

```csharp
[Theory]
[InlineData(1280f, 1)]
[InlineData(360f, 2)]
public void ACardOnPhoton(float width, int lines)
{
    using var tester = new PhotonTester(width: width, height: 640);

    tester.Pump(new ProfileCard("Ana Lima", "Principal Engineer, Platform Reliability and Developer Experience"));

    var role = tester.Find("Principal Engineer, Platform Reliability and Developer Experience");
    Assert.Equal(lines, role.Text!.Lines.Count);
    Assert.True(role.Bounds.Right <= tester.Root.Bounds.Right);
}
```

`Find` takes the name a screen reader announces, the same name `ComponentTester` finds the control
by on the web, and answers a `MeasuredNode`: the node laid out, its `Bounds` in dp from the
viewport's top-left corner, the `Lines` of its `Text` when it is text, and its `Children`. `Root` is
the whole page and `Layers` each open dialog, menu or sheet. A measurement you keep stays what its
frame measured after the next `Pump()`.

A `PhotonTester` takes the theme, the culture, the `width` and `height` in dp, the density, the theme
mode and the type scale, each optional. Text is measured by the engine's own stand-in metrics and
drawn as a bar per line, as Flutter's tests draw every glyph as a box, so a box you pin on a Mac is
the box CI measures on Linux. `ReadPixelsSrgb()` paints the frame on the CPU, through the reference
backend the SDK's own goldens are held to.

A `PhotonTester` also states what the person told their system: `contrast` (a `ContrastLevel`: `Standard` when omitted, or `Medium` or `More` to draw a token's pair for that level) and `reducedMotion` (false when omitted) beside `mode` and `typeScale`, each with a property of its name, and a component under test reads the last as `context.ReducedMotion`. A `ComponentTester` takes `reducedMotion` too, and the markup it draws is the markup the server's page would carry for that answer.

Photon has one UI thread a process, as an app does, so run the tests that measure on it one at a
time. In xUnit that is one line in the test project:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

A tester pumped from a second thread while another one is mounted fails, and says so.

### A text size the platform sets by its own function

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="platformTypeSize" src="src/eQuantic.UI.Native.Testing" -->

```csharp
// Android's answers at a font scale of 1.3, for Material's 14 and 45.
var tester = new PhotonTester(MaterialTheme.Instance, typeScale: 1.3f,
    platformTypeSize: size => size switch { 14 => 18.8f, 45 => 45, _ => size * 1.3f });
```

`typeScale` alone grows every size by that factor. `platformTypeSize` states the size the platform itself sets a text of a given size at, so a test runs a platform's curve on any machine: a style that grows by `TypeScaling.Platform` is laid out at its answer, and a `Linear` or a `Stops` style reads the factor. The tester's `TypeScale` property is the `TypeScale` built from the two.

### What Photon announces

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IReadOnlyList<SemanticNode> Semantics" src="src/eQuantic.UI.Native.Testing" -->

`Semantics` lists what a Photon shell hands VoiceOver, TalkBack or Narrator in the last frame, in
reading order. Each stop is a `SemanticNode`: its role, its name in `Label`, its value and the same
states an `Announcement` has, so the question you ask of the web is the one you ask here.

```csharp
using var tester = new PhotonTester(width: 360, height: 640);
tester.Pump(new Filters());

Assert.True(tester.Semantics.Single(stop => stop.Label == "Income").Selected);
```

## A page that hydrates

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class HydrationAssert" src="src/eQuantic.UI.Testing" -->

```csharp
public sealed class SiteFactory : WebApplicationFactory<Program>;

public class CataloguePageTests(SiteFactory site) : IClassFixture<SiteFactory>
{
    [Fact]
    public Task TheCatalogueHydratesAsTheServerDrewIt() => HydrationAssert.PageAsync(site, "/catalogue");
}
```

The tester above draws a component the way the server draws it. A page also has to survive the browser
taking it over, and that is where a real site's pages broke while every test of the server's HTML passed: a
label the browser drew blank, an icon size the browser refused, a string a static field kept in the first
request's language, a path the server rewrote to another page than the browser's router chose.
`HydrationAssert.PageAsync` serves the app on a port of the machine, loads the page as a browser does, runs
its own scripts against the server's markup, and throws a `HydrationException` that names, the most telling
first:

- an error the page reported (a component that threw in the browser, an icon size it refused);
- the browser's router choosing another page for the path than the server drew;
- a page the browser drew over instead of adopting, and why;
- a string the page read that no catalog holds;
- each text, attribute or element the browser drew differently from the server, with where it is and both
  values: `the text of div#app > section > p was 'Our cakes' on the server and '' in the browser`.

A page that hydrates as the server drew it returns its `HydrationReport`. The page runs in happy-dom, the DOM
the runtime's own tests run in, under the embedded bun the app was built with: the test project references the
app's project and `eQuantic.UI.Testing`, and installs nothing else, no Node, no npm, no browser. The package's
build finds the bun from the app the test project references.

- **The factory is served by Kestrel**, since a page's scripts are fetched over a socket. Hand it to
  `HydrationAssert` before anything starts it in memory (a client it created), or call `UseKestrel()` on it first,
  as the factory above may in its constructor.
- **The window is 1280 pixels wide** unless `HydrationOptions.Width` says otherwise, which decides the arm of
  every adaptive node, and the page has thirty seconds to load (`HydrationOptions.Timeout`).
- **Classes in another order, and the runtime's own `data-eq-*` markers, are no difference.**
- **A frame stays empty.** A `WebFrame` the page draws has a window at its address, as it has in a browser, with
  an empty document: nothing is fetched from the address, and what the page posts to it reaches a document that
  hears nothing. The frame itself is compared as any other element is, its address and its size included.
- **The browser can hold cookies.** `HydrationOptions.Cookies` names the cookies the browser holds for the page's
  origin before it asks for the page: they go with its request and with every request the page makes once it is
  drawn, its server actions included. A redirect on the way is followed as a browser follows it, and a cookie it
  sets reaches the page it leads to, `HttpOnly` kept, so no script of the page reads it: a page drawn for an
  editor behind a preview link is tested through that link. A Secure cookie reaches the page on the machine's own
  address, where the test serves it and a browser sends one too. A name that is not a cookie name, or a value with a
  space, a comma, a semicolon, a backslash or a control character, bare or between quotes, is refused before anything
  is served.

The cases are `tests/eQuantic.UI.Testing.Tests/HydrationAssertTests.cs`, over the pages of `tests/HydrationSite`.

### The browser's own settings

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SystemMode" src="src/eQuantic.UI.Testing/HydrationOptions.cs" -->

- **The browser can ask for less motion.** `HydrationOptions.ReducedMotion` is what the browser reports for the person's setting, false unless said. The page hydrates with motion as the server wrote it, since the server cannot know, and settles to what the browser reports right after; `HydrationReport.Html` is the page's body once it settled, so a test reads what the person is shown.
- **The browser's system can be dark.** `HydrationOptions.SystemMode` is the mode the browser reports for the person's system, light unless said. A page no one chose a mode for is served light, hydrates as it was served, and settles: what [shows the mode](DesignSystem#a-component-shows-the-mode) says dark in `HydrationReport.Html`.

## Not yet

- Work a component starts in `OnMount` and finishes after an `await` sets its state on whichever
  thread the `await` resumes on. A page's server data arrives through `PumpPageAsync`, which the
  tester runs to completion.
- The tester does not navigate: a link that has no tap handler of its own is followed by the browser,
  so `Tap` on it fails, saying nothing handles the tap.

The examples on this page are the tests in `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
and `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, which run on every build:
the page is copied from them.
