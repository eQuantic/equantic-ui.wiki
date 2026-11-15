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
        TextInput(_email, email => SetState(() => _email = email), label: "Email"),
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

Photon has one UI thread a process, as an app does, so run the tests that measure on it one at a
time. In xUnit that is one line in the test project:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

A tester pumped from a second thread while another one is mounted fails, and says so.

## Not yet

- Work a component starts in `OnMount` and finishes after an `await` sets its state on whichever
  thread the `await` resumes on. A page's server data arrives through `PumpPageAsync`, which the
  tester runs to completion.
- The tester does not navigate: a link that has no tap handler of its own is followed by the browser,
  so `Tap` on it fails, saying nothing handles the tap.

The examples on this page are the tests in `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
and `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, which run on every build:
the page is copied from them.
