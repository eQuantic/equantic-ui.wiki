# Photon: The Native GPU Engine

> 🌐 This page in: **English** · [Português](Photon-pt-BR) · [Español](Photon-es) · [Français](Photon-fr) · [Deutsch](Photon-de)

**Photon** runs an eQuantic.UI app in a native window. The components are the ones the web draws, and
Photon draws them pixel by pixel on the GPU (Metal on macOS and iOS, Vulkan on Android and Windows),
with no WebView and no Skia.

```bash
dotnet new equantic-native -n Notes
cd Notes
dotnet run
```

`dotnet run` opens a window on this machine. The template's app is two files: `Program.cs` declares
the app, and `AppShell` is its root, the same kind of component a web page is made of.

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

Under `dotnet watch run`, an edit to `Build` redraws the window with its state intact
([Hot reload](#hot-reload-dotnet-watch-run-and-the-app-follows)).

The rest of the page is what is particular to a native app: [the window, and a phone's back and
keyboard](#the-shells-photon-in-a-real-window), [running on a simulator](#running-on-a-simulator-or-emulator-today),
[drawing your own pixels](#drawing-your-own-pixels-canvas), [motion](#motion-that-means-what-it-says),
[shipping a macOS app](#shipping-a-macos-app-the-app-bundle) and
[what a screen reader hears](#accessibility-the-semantics-tree). How the engine draws, from its
architecture to its shaders and the numbers it is held to, is in [Photon Engine Internals](PhotonInternals).

## The native track is experimental in 1.0

1.0 promises the web track: an app written against it keeps compiling and keeps answering the same
through the 1.x line. The native track is not promised yet (*Since 0.2.0-preview.64*). Its
assemblies, every `eQuantic.UI.Native.*`, carry .NET's `[Experimental("EQX0001")]`, and their API
may change in a minor release.

An app built with `eQuantic.UI.Sdk.Native` writes nothing for it. Choosing the native SDK is
choosing the track, so the SDK suppresses EQX0001, and a publish says it once. A project that is not
a Photon app and uses a native assembly fails its build with EQX0001 until it says, in its own
project, that it means to:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

The components a Photon app places are the contract's, the same ones the web draws. What the promise
does not cover yet is how the native track draws them, and the track's own API.

## The shells: Photon in a real window

**macOS** (`eQuantic.UI.Native.Shell.MacOS`): an NSWindow hosting a CAMetalLayer, **zero third-party packages**, just slim typed `objc_msgSend` AppKit bindings. The Metal backend encodes each frame straight into the layer's drawable (per-pixel-format pipeline cache, BGRA8Unorm for windows); `PhotonHost.RenderScale` rasters at `backingScaleFactor` while layout/input stay in dp (retina). OS mouse/scroll/keyboard events route into the ordinary input pipeline, so press visuals, hover diffs and anchored menus behave exactly like the tests. Real San Francisco text and real pack icons render on screen. Two headless modes need no window at all: `--Eq:Photon:MaxFrames 120` presents that many frames and exits, and **`--Eq:Photon:ScreenshotPath out.png`** (with `--Eq:Photon:Mode Dark` for the other palette) renders ONE settled frame through the reference backend with the same CoreText metrics. That is the CI screenshot step, and the way a fidelity pass against a design handoff is checked. Calling `Run()` off the main thread says so in .NET terms instead of dying inside AppKit. Resize the window freely: the host adopts the viewport with all state intact.

**Neither headless mode tells you the app worked, and that is worth understanding before you build a
check on one.** A component that throws is CONTAINED — its subtree is replaced by a small red
surface and the app carries on, which is what a shipped app should do. Every automated signal sides
with the containment: the frames are presented, the exit code is zero, and the accessibility count
goes UP, because the containment surface has text of its own.

So the frame summary names what was contained:

    [photon] frames presented: 6 — CONTAINED: TitleBar

Names, not a count: a component that throws throws on every frame, so a count reports the frame rate
and buries the one fact worth having. It prints on both headless modes, and
`--Eq:Photon:StrictRender true` makes the process exit non-zero while anything is contained — off by
default, because containment is right in a shipped app and an exit code is not where a user hears
about it, and on for a self-test or a CI gate, where the opposite is true.

**iOS** (`eQuantic.UI.Native.Shell.iOS`): `PhotonApp.Run` is the entry point; the same engine presents through Metal.

The app runs under the scene life cycle, which an app built with the iOS 27 SDK cannot launch without,
and on Xcode 27 every app is built with that SDK, whichever .NET pack resolves. The SDK declares the
scene manifest in the app's Info.plist and the shell's `PhotonSceneDelegate` owns the window, so the
app writes no delegate and no plist key. The screen lives for the process rather than the scene: when
the system disconnects a scene in the background and connects a new one, the app comes back on the
page it left, with its state. In the background the shell draws nothing, and the first frame back is a
fresh one.

**Android** (`eQuantic.UI.Native.Shell.Android`): the app provides `CreateApp` (no `Main`); presentation goes through **Vulkan** (the Reference backend is the fallback).

The host lives with the ACTIVITY, not with its surface. Android destroys the surface every time the
app leaves the screen (Home, another app in front, the screen turning off), and the shell then
releases only what presented to it: the swapchain, the window, the backend. The app comes back on the
screen it was on, with its state. A rotation, a dark-mode switch, a keyboard attached or a density
change does not recreate the activity either: the generated launcher declares them as its own, and
the host follows the new size, palette and scale. The swapchain is rebuilt at the window's new size
and declares its images upright, so the compositor turns them to the panel: a phone turned with the
app in front shows the same screen, drawn the right way up and filling the window.

### The system back

The platform's back closes what is open. Every layer that dismisses already binds Escape (a
dismissible `Dialog`, a `BottomSheet`, a `Drawer`, an open menu or picker, a `ListDetail`'s compact
detail). `PhotonHost.Back()` runs that binding, and `PhotonHost.CanGoBack` says whether there is one.
A field inside a layer leaves with it. An edit in progress takes no back, and neither does a focus
ring alone, as a focused `TextField` holds no back in Flutter: on a phone the keyboard has already
spent the first back going down, keeping the caret, and a back that then only took the caret or a
ring away would read as a swallowed press.

An app that declares predictive back is asked BEFORE the gesture ends: the system draws the home
screen under the finger when the app has not registered for back. So the shell registers only while
`CanGoBack` is true, re-reading it after every frame; with nothing open, back is the system's and
leaves the app, as in every Android app. The generated launcher activity declares predictive back, so
the app writes nothing for it, and Android 14 and later read that declaration. Android 12 and earlier
deliver the back KEY instead, and so does Android 13, which reads the declaration only from the
application, where .NET for Android has no attribute to write it. The shell routes the key to the
same `Back()`, so one press is never handled twice.

### The phone's keyboard

Tapping a `TextEntry` (a `TextInput`, a `SearchField`), a code surface or a sheet on a phone opens the
platform's keyboard, and the edit ending closes it. The app writes nothing for it: the field it already
has is what the keyboard edits.

A phone's keyboard edits a DOCUMENT rather than sending keys: it reads the text around the caret,
replaces the word it autocorrected, marks the word it is suggesting for, takes a swipe or dictation.
So the shells hand the host the field's whole new state, a `TextEditingValue` (the text, the selection
and the composition, Flutter's names), through `PhotonHost.UpdateEditingValue`, and the app hears the
new text once, through `OnChanged`, as typing does. The word being composed is IN the value and drawn
underlined, so a search filters as the word is typed. An app that rewrites the value (a mask, a length
cap) ends the composition, and the keyboard is told. `TextInputSession` keeps the two in step: after
each frame it says whether the keyboard opens, starts over on another field, closes, or takes a value
the app changed, and it never sends the keyboard back an edit the keyboard made. A code surface and a
sheet keep their text to themselves and take the keyboard's keys and committed text, as on a desktop,
so code is never autocorrected.

The keyboard's area is `PhotonHost.ViewInsets`, Flutter's `MediaQuery.viewInsets`. The tree lays out
above it, the safe area it covers counts once, and a frame laid out shorter than the last one (the
keyboard rising, a rotation, a split screen) scrolls the field being edited into what is left. Where
nothing scrolls (a form that does not fit what the keyboard leaves, a phone on its side), the screen
is lifted until the field shows, as Android does for a window with nothing to scroll, and comes back
down with the keyboard. A field inside a `ScrollView` is the scroll view's to bring into view, and one
the person scrolls under the keyboard stays there, as in Flutter. Put a form in a `ScrollView` when
its top must stay reachable while a field is edited.

The keyboard's action key on a single line (Done) submits the field, as Enter does, and then puts
the keyboard away with the edit.

- **Android**: the surface view answers the keyboard with an input connection over a mirror of the
  field, described to it: a field that hides what is typed is not learned or suggested, a single line
  ends on the keyboard's Done key, and a code surface or a sheet is not a document. The first back
  hides the keyboard and the field keeps its caret, and a tap on it brings the keyboard back. Back
  with the keyboard down closes an open layer or leaves the app, as it does from a native field
  ([The system back](#the-system-back)).
- **iOS**: an invisible text view at the caret takes the keyboard, so UIKit runs autocorrection,
  suggestions, dictation and composition against it as it does for its own fields, and the candidate
  bar appears at the field.
- A hardware keyboard attached to a phone or a tablet reaches the host as on a desktop: arrows,
  Tab, Escape and the app's shortcuts, and a dead key's accent combines with the next letter
  (´ then a is á), which Android leaves to the editor and the shell does. Its copy, cut and paste go
  through the system clipboard, the same `ITextClipboard` a page's own Copy button asks for
  ([Capabilities](Capabilities)).

## Hot reload: `dotnet watch run`, and the app follows

Run any Photon app under `dotnet watch run`, edit a `Build` body, save, and the window redraws with
the new code and ALL state intact, within a tick. No SDK command, no configuration: the plumbing
ships in `eQuantic.UI.Native.Components` and every host signs up at construction.

The architecture is hot-reload-shaped by construction:

- a hot reload rebuilds every component on the next frame, so a patched `Build` body simply takes
  effect there;
- component state lives on the instance its position keeps, not in the objects an edit replaces, so
  nothing has to be migrated. Three clicks of counter state survive a reload because nothing touched
  them.

`PhotonHotReload` (the `[MetadataUpdateHandler]`) supplies the missing piece, the next frame
itself, because an idle window presents nothing and a metadata update arrives with no input event
attached. It does exactly two things:

1. wakes every live host through a bool the render loops already poll (macOS within 50ms, the
   phones on their next vsync), and
2. bumps a GENERATION the host compares **on its own render thread** to drop the content caches
   once (text rasters, icons, images). The keys are content, so most edits would miss them, but a
   patched rasterizer or an edited icon path is exactly the edit a person makes while tuning
   visuals. Nothing is mutated from the handler's thread.

Rude edits (new types, changed signatures) are the runtime's to refuse. `dotnet watch` answers
those with a restart, which is correct and needs nothing from the framework.

An app that publishes trimmed or ahead of time keeps this: an edit reaches a running app through .NET's
startup hook, which trimming turns off, and the SDK leaves it on for the Debug build `dotnet watch`
runs, while a publish is trimmed as usual. Each edit says on the app's console how long it took to
reach the window: `[eQuantic.HotReload] drew the edit 12ms after it was applied`.

Mobile: the same registry serves the iOS and Android hosts (their vsync ticks poll the same bool),
so hot reload works in the SIMULATOR. A physical device needs `dotnet watch` to reach the process,
which is a deploy-channel question, not a framework one.

### Running on a simulator or emulator today

Only the desktop loop is one command today (`dotnet run`, `dotnet watch run`); the phones are a recipe
by hand. What works, and the traps to know:

- **The Xcode version check is off by default.** .NET for iOS refuses the build (E0191) unless the
  installed Xcode's `MAJOR.MINOR` equals the one its SDK pack recommends — a version comparison, not
  a capability check. Installing the "right" Xcode does not settle it either: WHICH pack resolves is
  decided by the workload manifest, not by the Xcode you have, so a machine carrying Xcode 27.0 and
  the 26.0, 26.5 and 27.0 packs still resolves 26.5 and is told to fetch Xcode 26.6. The SDK sets
  `ValidateXcodeVersion=false` for the iOS target framework, and only when you have not: put
  `<ValidateXcodeVersion>true</ValidateXcodeVersion>` in your csproj to have the comparison back. A
  toolchain that genuinely cannot build still fails, with the error from the thing that failed.
- **iOS Simulator**: `xcrun simctl boot <udid>`, then
  `dotnet build -f net10.0-ios -r iossimulator-arm64 -c Release` (a Debug build installs a `.app`
  without assemblies and crashes on launch), `xcrun simctl install booted <path>.app`,
  `xcrun simctl launch booted <bundle id>`. `Console.WriteLine` goes NOWHERE on iOS — read the
  unified log (`xcrun simctl spawn booted log show --last 45s --predicate 'processImagePath CONTAINS
  "<App>"'`). Launch arguments never reach `Main`; configuration travels as environment
  (`SIMCTL_CHILD_Eq__Photon__MaxFrames=90 xcrun simctl launch …`). An "AOT module … out of date" crash
  after rebuilding a shell means stale `obj/` and `bin/` for the iOS TFM — delete them.
- **Android emulator**: start it with **`-gpu host`** — with `swiftshader_indirect` there is no
  Vulkan, Photon falls back to the software Reference backend, the UI thread pins at 100% and every
  accessibility query times out. Build `-c Debug -p:EmbedAssembliesIntoApk=true` (otherwise the APK
  carries no assemblies), then `adb install -r` and `adb shell am start`. Configuration travels
  through an `@(AndroidEnvironment)` file (`Eq__Photon__MaxFrames=90`); `setprop debug.mono.env` does not.
  What the on-screen keyboard and the shell say to each other is logged after
  `adb shell setprop log.tag.PhotonInput DEBUG`, from the next edit on (`adb logcat -s PhotonInput`).
  A field that hides what is typed shows only how long its text is there.

## Drawing your own pixels: `Canvas`

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

Everything else in the vocabulary is composed from nodes, which is right for a user interface and
wrong for a visualization: a sunburst of a million files, a physics-driven set of bubbles, a chart
whose geometry is recomputed from data that never stops. Those are ARITHMETIC over a box, and
expressing them as thousands of retained nodes pays a reconciler pass to say what a loop could say
directly.

```csharp
Canvas(painter =>
{
    foreach (var slice in slices)
        painter.FillAnnularSector(cx, cy, slice.Inner, slice.Outer, slice.Start, slice.End, slice.Ink);
},
onPointerMove: p => Highlight(SliceAt(p.AngleFrom(cx, cy), p.DistanceFrom(cx, cy))),
label: "Disk usage by folder")
```

**The pointer arrives in the CANVAS's coordinates**, which is what makes the hit test the app's:
polar for a sunburst, per-particle for a simulation. The engine hands over the point and does not
pretend to know what was drawn there. A press captures, so a drag that leaves the box still belongs
to the canvas; a canvas with no handlers registers no region at all, so on Photon pure ornament never
swallows the press underneath it. On the web that press stays on the drawing, as on any picture.

**The painter's vocabulary is the ENGINE's** — rounded rectangles, circles, annular sectors,
strokes — and there are no arbitrary paths, because Photon is an SDF rasterizer and a path engine is
a v2 fence. That constraint is what buys a second target for free: the same calls become inline SVG
on the web, so a visualization is written once. Degenerate input draws nothing by the engine's own
rules (a non-positive outer radius, an end angle at or before the start, an inner radius reaching the
outer), and both targets are pinned against those rules rather than against each other.

### A drag on a touch screen is the canvas's

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

A canvas whose handlers follow a drag, an
`onPointerDown` and an `onPointerMove`, claims the finger on the web (`touch-action: none`), so a phone
does not scroll the page under the drag and cancel the pointer stream the handlers follow. One that
only hovers (a chart's tooltip) or only takes a press leaves the finger to the page, so a chart as wide
as the screen never traps its scroll. Photon routes the touch to the canvas's region already.

### A press that ends without its up is cancelled

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="OnPointerCancel" src="src/eQuantic.UI.Primitives/Nodes/CanvasNode.cs" -->

A press the canvas took can end with no up: the system takes the
pointer away, another press goes down while it is still followed, the browser turns a touch into a scroll, or, on
the web, the press loses its capture, the canvas's element leaving the page among the ways.
`onPointerCancel` is called once, in place of the up, and no up follows, so a drag the canvas draws (a selection, a
stroke, a slider of its own) is dropped rather than left open. A canvas that listens for the cancel alone takes the
press, as one that listens for anything does.

```csharp
Canvas(painter => DrawSelection(painter, selection),
    onPointerDown: p => selection = Selection.From(p),
    onPointerMove: p => selection = selection?.To(p),
    onPointerUp: _ => Commit(selection),
    onPointerCancel: () => selection = null)
```

## What a Photon app follows from the system

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Every shell states all four settings of [`SystemSettings`](DesignSystem#the-persons-settings-mode-contrast-less-motion-and-text-size) when the app starts, and follows each one its platform announces while the app runs, with no restart and no loss of state. The app writes nothing. The one thing it can fix is the mode (`PhotonOptions.Mode`), which the system's never replaces, and a mode the app switched to through `IThemeController` stays until the app switches again: neither the system's own change of mode nor a change of any other setting takes it back, and `Apply(null)` follows the system once more. A component that shows the mode reads it as `context.AppMode` ([A component shows the mode](DesignSystem#a-component-shows-the-mode)).

| | Mode | Contrast | Less motion | Text size |
|---|---|---|---|---|
| **iOS** | the screen's trait | Increase Contrast, a trait | Reduce Motion, followed through its notification | Dynamic Type: Body's size at the person's size over Body's at the default |
| **Android** | the night mode, a configuration change the activity handles itself | the contrast level, from Android 14: `Medium` from 1/3 and `More` from 2/3 | "Remove animations", read from the animators' own switch | the font scale, a configuration change the activity handles itself |
| **Windows** | the apps' light or dark setting | the high contrast feature | client-area animations being off | the text size setting |
| **macOS** | the window's effective appearance | Increase Contrast | Reduce Motion | 1, as macOS offers an app no public read of the person's text size |

- **iOS** follows the mode, the contrast and the text size through one registration for the three traits (the trait-change callback below iOS 17).
- **Android** follows the animators' switch through its duration-scale listener from Android 13 and an observer of the setting below it, and reads all four again whenever the activity resumes. A change of the font size used to rebuild the activity, and the app's screen and state with it, because the generated launcher did not handle it; the launcher now handles `FontScale` itself, so the app stays on the tab it was on.
- **Windows** reads all four again whenever the system says a setting or the theme changed, and the title bar follows the mode.
- **macOS** follows the mode, the contrast and less motion while the window is open: AppKit tells the window's content view that its effective appearance changed, and the workspace posts that its accessibility display options changed. The type scale stays 1: macOS has a text size setting (System Settings > Accessibility > Display > Text size), which applies to the apps that pane lists, all Apple's, and to the system's own surfaces, and Apple gives any other app no public read of it and no announcement of its change.
- **The web** asks the browser for `prefers-reduced-motion` once and follows its change event ([A component asks for less motion](DesignSystem#a-component-asks-for-less-motion)).

Every text role grows as its theme states ([How a role grows](DesignSystem#how-a-role-grows-with-the-persons-text-size)), so a role with a ceiling never grows past it. A component reads the setting it needs as `context.ReducedMotion` and `context.TypeScale`.

### The function the platform sizes type by

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

The text size a shell hands its host is a `TypeScale`: the factor, and the size the platform itself sets a text of a given size at (`SizeOf`). A style that grows by `TypeScaling.Platform` is set at that answer, so the platform's own curve is the one in effect.

| Shell | Factor | The size of a text |
|---|---|---|
| **iOS** | Body's size at the screen's traits over Body's at the default text size | what `UIFontMetrics.default` scales the size to |
| **Android** | the configuration's font scale | what `TypedValue.applyDimension` answers for that many scaled pixels |
| **Windows** | the text size setting | the size times the factor |
| **macOS** | 1 | the size itself |

Android 14 stopped scaling type by one number: at a font scale of 1.3 a text of 14dp is set at 18.8 and one of 45dp stays at 45. Below Android 14 the answer is the size times the scale. A change of the text size reaches the next frame as a new `TypeScale`, with no restart. A shell built by hand states `TypeScale.Proportional(factor)` or `TypeScale.OfPlatform(factor, size)`, keeping `size` in a field so that two reads at the same text size are equal.

## Motion that means what it says

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

A `BoxStyle.Transition` glides on Photon as it does on the web. Colours, opacity, the transform's components, the elevation shadow
and a fixed size all interpolate under the box's own spec — its duration, its delay, its curve —
and a channel the author left out of `Channels` snaps, through the same call.

```csharp
new Box(new BoxStyle
{
    Background = hovered ? theme.SurfaceSubtle : theme.Surface,
    Elevation = hovered ? 3 : 1,
    Transition = TransitionSpec.Of(StyleChannels.Colors | StyleChannels.Shadow, Motion.State),
})
```

Two consequences worth stating, because neither is obvious:

- **The shadow grows rather than swapping.** A card lifting from elevation 1 to 3 interpolates the
  offset, blur, spread and colour; one dropping to 0 FADES, which `if (Elevation > 0)` could never
  draw. Level 0 is a real spec — zero geometry, transparent colour — so there is no special case.
- **A gliding size is laid out at the interpolated value**, so everything downstream of it follows:
  the child's wrap, the siblings' share of the row. That is what `transition: width` does in a
  browser, and it is why the Size channel lives in layout rather than in paint.

A named curve means the same thing on both targets: the solver does what browsers do, so
`Motion.Press` is CSS's `cubic-bezier(.2,0,0,1)` on Photon too. The solver, `CurveEvaluator`, is
the host's: on the web a transition is a CSS timing function, so the runtime ships no twin of it, and
a component that names it fails the build with `EQ2010` (*since 0.2.0-preview.61*).

## Shipping a macOS app: the `.app` bundle

*Since **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

A desktop head built with `eQuantic.UI.Sdk.Native` on macOS comes out as an APPLICATION, not a
process with a window: after `Build`, the SDK writes `<ApplicationTitle>.app` beside the build
output — `Info.plist` from the project (`ApplicationTitle`, `Version`, the bundle id from
`EqBundleId`, default `com.equantic.<assemblyname>`), the icon from the same `Assets/AppIcon`
that feeds the phones, the capability manifest read from the assembly — and signs it ad hoc under
that identifier. Opt out with `<EqMacAppBundle>false</EqMacAppBundle>`.

### One id on every platform

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

`EqBundleId` is the app's id wherever it ships: the bundle identifier of the Mac and of the iPhone, and Android's package.

```xml
<PropertyGroup>
  <EqBundleId>com.acme.wallet</EqBundleId>
</PropertyGroup>
```

.NET's own name for it, `ApplicationId`, is given the same value, and an app that states only that one has the same id
everywhere too. Two different ids stop the build ([`EQ4014`](Diagnostics)). An app that ships under another id on one
platform gives `EqBundleId` a `Condition` on the `TargetFramework`.

An app that states none is `com.equantic.` and its assembly's name in the letters both systems take: small letters, digits
and dots, so `My_App` is `com.equantic.myapp`. A build for a phone or a Mac that is not Debug warns of it
([`EQ4015`](Diagnostics)): set yours before the app reaches a store or a customer, since an id cannot change after that.

### Signing an app you can actually ship

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

Ad hoc is right for development and honest about what it is: it proves nothing about origin. A
PUBLISHED build says who it is, and the moment it does, macOS applies the hardened runtime — which
forbids things by default and does not refuse them politely. Code that needs one of them is not
denied, the process is killed.

```xml
<EqSigningIdentity>Developer ID Application: Your Org (TEAMID)</EqSigningIdentity>
```

That one property is the whole switch: it replaces the ad-hoc signature and turns the hardened
runtime on with it (`EqHardenedRuntime` overrides that default either way).

What your own code needs, it says in C#, on the builder, beside everything else it declares:

```csharp
builder.Entitlements.RequireNetworkClient();
builder.Entitlements.RequireUserSelectedFiles();
```

**What the .NET RUNTIME needs, the SDK declares itself**, and this is the part worth reading twice
because it is measured rather than assumed: a framework-dependent .NET app under the hardened
runtime **cannot launch at all**. Library validation refuses Microsoft's own `libhostfxr.dylib`
before a line of your code runs — *"mapping process and mapped file (non-platform) have different
Team IDs"* — and shipping the runtime inside the bundle does not help, which is the reasonable guess
and the wrong one. So the SDK adds `disable-library-validation` and `allow-jit` when hardening is on
and the app is not fully AOT, logs what it added, and leaves you declaring only your own needs.

`PhotonEntitlements` names the keys that matter, each saying WHEN you need it, and `Require(key)`
takes any other — the list is Apple's and it grows. `EQ3004` refuses a key built at run time, because
entitlements are signed in at build.

**If you embed wasmtime, the key you declare is `RequireUnsignedExecutableMemory()`, not
`RequireJit()`.** The names mislead: `allow-jit` covers pages mapped Apple's way (`MAP_JIT`), which
is what .NET's own JIT uses — and which is why the SDK already puts it in a hardened non-AOT bundle
for you. wasmtime writes plain executable memory instead, so that one key is the whole requirement,
and declaring `RequireJit()` beside it is a harmless no-op. What decides is how the engine maps its
pages, not that it runs WebAssembly: another WASM runtime may well use `MAP_JIT`, and then the SDK
has already covered it.

Measured with a real certificate, all three rows: JIT alone SIGKILLs at the first use, with
`"namespace":"CODESIGNING"` and `"indicator":"Invalid Page"` in the crash report; JIT plus unsigned
passes; and unsigned ALONE passes too, which is what proved the JIT declaration was never the
variable. Under `PublishAot` the SDK declares nothing for you, so an AOT app works its own recipe out
— nobody has measured that one.

Worth knowing because nothing without a signing certificate exercises the hardened runtime at all, so
this survives a fully green suite and appears at your first notarized release.

Three rules keep the signature honest:

- **The bundle is the payload.** `Contents/MacOS` is rebuilt from the build output every time,
  never accreted — a file the output stopped producing does not linger inside the app.
- **`runtimes/` is an allowlist** (`osx*`, `unix*`). Only RIDs a macOS process can load go in; a
  package that also ships `browser-wasm` or `linux-x64` native assets (Microsoft.Data.Sqlite does)
  does not make `codesign --deep` refuse the whole bundle.
- **A signing failure fails the build**, rather than leaving the app with its previous signature: an
  identity that flips between builds is how a Full Disk Access grant silently evaporates, because TCC
  keys its grants to the signing identity.

### The app you ship comes from `dotnet publish`

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

The bundle lands INSIDE the publish directory, beside the loose files, which is where MAUI puts
its own and therefore where tooling already looks, and every publish decision reaches it: trimming,
self-contained, single-file, AOT. Nothing to configure: `dotnet publish` produces it.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/My App.app
```

**Trimming works.** An app never names its shell in code, so the SDK roots what it added, annotates
the seams the container reaches through, and turns on the configuration binding generator in the
assembly that binds its settings. A trimmed app publishes with no trim warnings.

### Native AOT: the matrix, row by row

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="aot-windows" src=".github/workflows" -->

A Photon app publishes to a native image with `PublishAot`, and CI holds it. The project says one line, and the
SDK does the rest:

```xml
<PublishAot>true</PublishAot>
```

```bash
dotnet publish -c Release -r win-x64
```

What is held is a matrix, one row for each platform the claim covers, and a row exists only when a CI job
publishes, counts and runs it:

| Platform | Shell | Backend | Trimming and AOT warnings | CI |
|---|---|---|---|---|
| Windows (`win-x64`) | Win32 | Vulkan where a driver exists; the Reference backend where none does (the runner has none) | **0** `IL2xxx`/`IL3xxx` | `aot-windows` |

The row is the desktop sample (`samples/PhotonDesktop`: the component gallery, the charts, the spreadsheet with its
formulas, the code editor), published through the same SDK a developer's app uses. The job fails on a trimming or
AOT warning that the committed baseline does not hold, and names its code and its source; the baseline may only
shrink, and holds no entry today. Then it runs the image with 120 frames and reads what it prints, never only its exit
code: the image presented 120 frames through the Reference backend, built its 124 accessibility elements through UI
Automation and exited by itself with code 0. A process that never started, or never drew, is a failure.

**Not covered yet:** macOS (a native image of the sample is made and draws on a Mac, but CI does not hold it, and its
development bundle needs `UseAppHost` under `PublishAot`), iOS, Android and Linux (Photon has no Linux shell yet). Each
is a row of its own, and none is promised by this one.

### Saying what the system reads about your app

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

The Info.plist is written from C#, on the same builder as everything else:

```csharp
builder.Bundle
       .Copyright("© 2026 Acme")
       .Category(AppCategory.Utilities)
       .MinimumSystemVersion("13.0")
       .Agent()                       // a menu-bar app: no Dock tile (Apple calls it LSUIElement)
       .UrlScheme("acme")             // acme://… opens this app
       .Key("NSSomeNewAppleKey", "value");   // the escape hatch, still in C#
```

A declaration WINS over the framework's own value for the same key, and no key is written twice.
`Category` is an enum rather than `public.app-category.utilities`, because that string is a typo
away from being silently ignored and nobody should have to look it up.

One thing the SDK fixes without asking: Apple's version is one to three integers, and a .NET
prerelease version is not, so a bundle carrying it is refused by notarization. `0.2.0-preview.46`
becomes `0.2.0`, and the build says so once.

### What an iPhone reads of it

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

The same facts reach an iPhone's Info.plist, the ones stated by name included:
`builder.Bundle.Flag("ITSAppUsesNonExemptEncryption", false)` answers the question Apple asks about an app's
encryption. What the app states wins there too, over the name and the version .NET for iOS writes by itself.

Three stay out, because only a Mac reads them: `Category`, `MinimumSystemVersion` and `Agent`. The compiler says so at
the line, with .NET's own warning for an API a platform has no use for (`CA1416`). A `Program.cs` that serves a Mac
and a phone states them for the Mac:

```csharp
builder.Bundle.UrlScheme("acme");
if (OperatingSystem.IsMacOS()) builder.Bundle.Agent().Key("CFBundleDisplayName", "Acme for Mac");
else builder.Bundle.Key("CFBundleDisplayName", "Acme");
```

The build reads that `if`, so each system's manifest takes the lines that run on it: the Mac's name above never reaches
the phone, and the phone's never reaches the Mac. It reads `!`, `&&`, `||` and `else`, and not a `return` above the call.

Three keys come from the project's file and are left out when stated by name: `CFBundleIdentifier` (`EqBundleId`),
`MinimumOSVersion` (`SupportedOSPlatformVersion`) and `CFBundleExecutable` (`AssemblyName`). A line that states one of
them, or a key only a Mac reads, by its name is a warning in an iPhone's build ([`EQ3009`](Diagnostics)), which the
same guard answers.

### An iPhone app that has an Info.plist of its own

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

No app has to have one. Where there is one, for a sign-in package that asks for its own scheme say, it counts beside
what the app states in C#:

```csharp
builder.Bundle.UrlScheme("acme");          // acme:// opens the app, beside the scheme its file lists
builder.Workspace.OpensMail();             // asked about once, whichever side says it
```

- The schemes the app answers to, the schemes it asks about and what the device must have hold both sides', each once.
- The orientations the file lists replace the SDK's portrait, since such a list says which way the app does not turn.
- A key with one value has one answer: a fact stated by name in C# wins over the file's, and the file's sentence for a
  permission wins over the one in C#.

What a package's partial manifest lists counts too. Where the app's file fills the same list, .NET for iOS keeps the
package's alone by default, and what the app states in C# joins that.

### Notarization and a disk image

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

Apple scanning the signed app and issuing a ticket, without which a downloaded app is refused with
"cannot be opened because the developer cannot be verified". It is always the same three steps, so
the SDK does them: zip the way `notarytool` expects, submit and WAIT, then staple the ticket into
the bundle so it verifies with no network at all.

```xml
<EqSigningIdentity>Developer ID Application: Acme (TEAMID)</EqSigningIdentity>
<EqNotaryProfile>acme-notary</EqNotaryProfile>
<EqPackageFormat>Dmg</EqPackageFormat>
```

Credentials never live in the project: either a `notarytool` keychain profile, or
`EqNotaryAppleId` + `EqNotaryTeamId` + `EqNotaryPassword` from a CI's secrets —
a laptop has a keychain and a build agent does not. Each of them reaches `notarytool` as an argument of
its own, with no shell reading it, and the build does not echo the command line that carries the
password (*Since 0.2.0-preview.62*). A diagnostic or a binary log still records every task's
parameters, so the one of a notarized publish is not a file to share. The disk image is built from the STAPLED bundle,
so the ticket travels inside it and the app verifies offline the moment it is dragged out.

**Not yet proven end to end.** The steps run in order and fail loudly on a credential that does not
exist, and no bundle has actually been notarized by anyone here — nobody has a *Developer ID
Application* certificate yet, which is what the last line of this needs rather than more code.
Said plainly because a page describing a feature nobody has run is a page that should say so.

## Accessibility: the semantics tree

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PhotonAccessibility" src="src/eQuantic.UI.Native.Shell.iOS" -->

Photon draws its own pixels, so the OS sees one opaque view, and without a semantics tree the app
is INVISIBLE to a screen reader. The tree is a first-class frame artifact:

- **`SemanticsTree.Collect(frame)`** (shared, target-neutral) derives reading-order semantics from
  the realized layout, page AND overlay layers both, so dialogs are seen. Roles: StaticText, Button,
  Link, TextField, CodeField, Slider (an Adjustable), Image (labelled Icon), Checkbox, Switch,
  GridCell, ProgressIndicator, Group, one for each pressable role, and the tab bar, the radio group,
  the combobox and the dialogs (both below). A control's inner text is
  its accessible name (the web's `<button>text</button>` rule); a labelled `Icon` announces, an
  unlabelled one is decoration; `TextEntry.Label` names a field. Identity is the node's POSITION,
  an integer id its element keeps from mount to unmount (`SemanticNode.Id`), the same identity
  presses, focus and scroll use, because a rebuild replaces the nodes and references go stale. A
  link inside a paragraph has an id of its own, which the paragraph's position keeps.
- **Scrolled-out content is included**, exactly like `FocusStop` and deliberately unlike pointer
  hit regions: linear navigation reaches below the fold; clipping guards the pointer, not the reader.
- **`PhotonHost.Semantics()`** exposes the tree; **`PhotonHost.Activate(id)`** runs a control
  the way a tap does (resolved out of the current frame's regions, refusing disabled); adjustable
  elements answer increment/decrement actions through `Adjust(id, direction)`.
- **macOS bridge** (`PhotonAccessibility`): the content view answers `accessibilityChildren` with
  `EQAXElement`s (an `NSAccessibilityElement` that can be pressed): role and subrole, label, value,
  enabled,
  y-flipped `accessibilityFrameInParentSpace`, the node's id as `accessibilityIdentifier`, and
  `accessibilityPerformPress` routed through `Activate`. Each node keeps ONE element for as long as
  it lives, told what the node says now at every query, and released only when the node leaves the
  tree, so the element VoiceOver stands on never dies under it. The content
  view is itself the `AXGroup` the window lists, the elements' parent. Its focused element is the
  element of the node with the keyboard, and VoiceOver is told when the keyboard moves
  (`NSAccessibilityFocusedUIElementChangedNotification`), once an assistive app has read the tree.
- **iOS bridge** (`PhotonAccessibility`): the `PhotonView` is an accessibility CONTAINER whose
  elements are built from the tree in reading order: role mapped onto `UIAccessibilityTrait`s,
  frames converted into screen space, the node's id as `accessibilityIdentifier`, and the double tap
  and the adjust swipe exported as `accessibilityActivate` / `accessibilityIncrement` /
  `accessibilityDecrement`, routed through `Activate` and `Adjust`. A check is a button
  whose VALUE is `"1"`/`"0"`, UIKit's own contract for a toggle, which is why the state is
  announced in the user's language without the framework shipping either word. Disclosure rides
  iOS 17's `accessibilityExpandedStatus`. Elements are rebuilt when the tree CHANGES rather
  than per query (VoiceOver asks for the list while walking it), and `LayoutChanged` is posted only
  while VoiceOver is running.
- **Android bridge** (`PhotonAccessibility`, an `AccessibilityNodeProvider`): the `PhotonSurfaceView`
  answers for a VIRTUAL hierarchy: one child per semantics node, the role as the platform's class
  name (`android.widget.Button`, `CheckBox`, `RadioButton`, `Switch`, `SeekBar`, `EditText`,
  `ImageView`, `TextView`), bounds in screen pixels, `ACTION_CLICK` through `Activate`, scroll forward/back
  through `Adjust`, and explore-by-touch answered from `dispatchHoverEvent`. Disclosure is an
  ACTION there rather than a flag: offering expand is how a node says it is closed. The view must
  declare itself `IMPORTANT_FOR_ACCESSIBILITY_YES`, since it is the only view in the window, and
  without that the window has no accessible root at all.
- **Windows bridge** (`UiaBridge`, UI Automation): the window answers `WM_GETOBJECT` with a fragment
  root, and every node is an element of its own beneath it, which Narrator, NVDA and Inspect read
  (below).
- **Two fences, one on each phone**: neither platform has a third check state, so a `mixed` checkbox
  is announced without one rather than claiming to be off; and Android has no link class, so a link
  is announced as what it does.
- **Proof**: `SemanticsTests` pin order, naming, dialog visibility, disabled surfacing and the
  activate action, plus the PARITY GATE `SemanticsMatchFocusStops`, which keeps the semantics walk
  and the input walk from ever drifting apart. Each shell's self-test then asks the PLATFORM, not
  the tree: the macOS window prints its live `accessibilityChildren`, the iOS controller sends the
  real Objective-C selectors, and on Android `uiautomator dump` reads the app from outside through
  the same service pipeline TalkBack uses. The same screen answers with the same 26 elements on all
  three. On Windows, `UiaClientTests` asks UI Automation itself, from another apartment, what it reads
  in a real window.
- Web parity is native to the web realizer (real `<button>`/`aria-label`/placeholder), so nothing
  is owed there. The tree is target-neutral and every shell has its bridge.

### Windows: UI Automation

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

A Photon window on Windows is read through UI Automation, from the same semantics tree VoiceOver
and TalkBack read, and the app writes nothing for it.

- **One element per node**, a direct child of the window's root in reading order, found by the
  node's id (its `AutomationId`) for as long as the node lives. A position that comes to hold
  another KIND of node, another role or a state that gives it another pattern, is another element,
  as on the Mac: a reader keeps the control type and the patterns it read.
- **The control type** is the role in the words Chromium's Windows provider gives the same ARIA
  role (`NativeRole.Uia`): a field is an `Edit`, a check a `CheckBox`, a switch a `Button`, a tab a
  `TabItem` inside a `Tab`, a dialog a `Window` whose `IsDialog` is true, a grid a `DataGrid` of
  `DataItem`s, a splitter a `Thumb`.
- **The patterns follow the state**, as Chromium decides them, so a reader is never handed two ways
  to press one thing: a check or a switch is `Toggle` and never `Invoke` beside it; a radio and a
  picked tab, option, tree row or cell are `SelectionItem`; a node that opens is `ExpandCollapse`;
  a field and a combobox are `Value`; a slider and a progress bar are `RangeValue`, read-only where
  nothing adjusts it; a table or a grid is `Grid` and its cells `GridItem`; `Invoke` is what is left
  of a pressable. A tab carries no `Invoke`.
- **The properties**: the label is the name, the description the help text, a heading its level, a
  live region its live setting, a tree row its level and place, a value that fails its validation
  `IsDataValidForForm` false, and the current destination `current=page` in its ARIA properties.
- **Acting**: `Invoke`, `Toggle`, `Select`, `Expand` and `Collapse` run the node through `Activate`,
  as a press does; `RangeValue.SetValue` takes one step toward the value through `Adjust`; and
  `SetFocus` lands on a stop without pressing it, into a field, where a reader types as a person
  does. Setting a field's text through UI Automation is not offered yet.
- **What changes is said after the frame that changed it**: the keyboard moving, each pattern's new
  state, and each live region's words as a notification, an assertive one as the most important.
  Nothing is raised before a reader has asked for the window, or while none listens, so a window
  nobody reads pays nothing.
- **One thread**: UI Automation calls the bridge on the window's own thread, between two of its
  messages, so a reader never reads a frame half built. That needs a single-threaded apartment,
  and the `Main` the SDK writes declares one (`[STAThread]`), as every Windows UI thread does. A
  window opened on a thread that is not one keeps UI Automation off and prints why.

#### Where a field's caret stands

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

A field and a code surface are also read through UI Automation's `Text` pattern, so Narrator hears
where the caret is and what is selected, and reads the character, the word or the line the caret
moved by, as in any Windows edit control ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)).

- The field's text is its document range. Its selection is one range, the caret's range of nothing
  when nothing is selected, and a field nobody is editing has none.
- A range moves by character (a whole grapheme, never half an emoji), by word, by line and paragraph
  (at the text's own line breaks), and by document.
- A password field's text, on every shell, is the dots it draws, one for each character of the secret: a
  reader is never handed the secret, and the caret counts in the dots.
- Selecting a range moves the field's selection, as dragging over the text does.
- The caret moving raises `TextSelectionChanged`, and the text changing raises `TextChanged`.
- A range's rectangles are not reported: the node knows where the field is, not where each glyph is.

#### A password's field

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

A `TextEntry` whose `Obscure` is set is said to be a password's, as the web's `type="password"` is
([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)): UI Automation's `IsPassword` is true for it, so Narrator names it a password and does not
echo what is typed, and on Android the node's password state is set, which TalkBack reads the same
way. A field whose dots are shown and hidden again tells a reader so, as the same element.

##### On the Mac and on iOS

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SecureTextFieldSubrole" src="src/eQuantic.UI.Native.Shell.MacOS" -->

On the Mac such a field is AppKit's secure text field, the `AXSecureTextField` subrole that
`NSSecureTextField` and WebKit's `type="password"` carry, so VoiceOver names it a secure text field and
does not echo what is typed. A field whose dots are shown loses the subrole, as the same element. iOS
has no public word an app's own accessibility element can say it with: UIKit's traits name no secure
field, and its `secureTextEntry` is read from a text input, which the field's element is not. There
VoiceOver names it a text field, and reads its value as the dots it draws, never the secret ([#2419](https://github.com/eQuantic/equantic-ui/issues/2419)).

### TalkBack hears a field's caret and its edits

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FieldEdits" src="src/eQuantic.UI.Native.Components" -->

On Android a field tells TalkBack what its own edit field tells it ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)): the node says where
the caret and the selection stand, and a field a person types into says it is editable, which is
where TalkBack moves the caret by character, word and line. After each frame, a field whose text
changed reports where the change starts and how much went and came, so TalkBack speaks the
characters typed or deleted, and a field whose caret moved reports its two ends, so TalkBack reads
what the caret moved over. A change is never told as half an emoji. A code surface hands a reader the
lines around its caret, a window that slides as the caret moves between lines, so there a change is
told as an edit only when it ends where the caret now stands, as typing, deleting and pasting do.

### A reader follows the caret through long code

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FieldReading" src="src/eQuantic.UI.Native.Components" -->

A code editor of any length is read on Android and on Windows as those systems' own editors are
([#2262](https://github.com/eQuantic/equantic-ui/issues/2262)):
TalkBack and Narrator read the line, the word or the character the caret moved over wherever it
stands, and an edit made away from the caret, as a replacement everywhere makes one, is told too.

- Both are handed the whole text, and not the lines around the caret, so a span a reader holds keeps
  its text while the caret moves. On Windows what the field says it shows is the lines around the caret.
- Android is handed up to 32,000 characters of a field. A longer text goes as the part of it around
  the caret, and a reader hears the same moves and edits.
- A caret that steps over a fold is heard over the lines that are drawn, and not over what the fold hides.
- A reader that lands in the editor on the Mac, on iOS and on the web hears the lines around the caret,
  ten on each side, and not the whole file.
- A model of your own behind a `CodeSurface` answers its whole text in `ReadWhole()`, beside the lines
  of its `Reading`, and says there which spans of it no row draws.

### Each pressable role, in each platform's words

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

A radio, a tab, a menu item, an option and a navigation destination each reach the tree as their
own role, with their state where the web puts it, and each bridge says it in the platform's own
words.

| `PressableRole` | macOS (AppKit) | Android class | iOS (UIKit) | Windows (UI Automation) | State |
|---|---|---|---|---|---|
| `Radio` | `AXRadioButton` | `RadioButton` | button, selected when chosen | `RadioButton` | checked, as `aria-checked` |
| `Tab` | `AXRadioButton`, subrole `AXTabButton` | `View` | button | `TabItem` | selected, as `aria-selected` |
| `MenuItem` | `AXMenuItem` | `MenuItem` | button | `MenuItem` | none |
| `Option` | `AXMenuItem` | `View` | button | `ListItem` | selected, as `aria-selected` |
| `Destination` | `AXButton` | `Button` | button | `Button` | current, as `aria-current` |

AppKit's, Android's and UI Automation's words follow the W3C Core-AAM for the same ARIA role, which
is what Safari and Chrome expose for the web half of the same component, with two departures. An option is
`AXMenuItem`, the word for a choice in macOS's own popups, where Core-AAM's `AXStaticText` would read
it as a paragraph. A destination keeps a button's words on all three, as the web's
`<button aria-current="page">` does, because a `ListItem` is a destination only while it is the
current row. Android has no class for a single tab, option or menu item, so TalkBack reads the
item's words and its state, the way Android's own menus sound. UIKit has a role for none of the
five, and says a chosen radio the way its segmented controls do, with the Selected trait, rather
than with a toggle's "1" or "0".

Where they are heard: a menu's items, a select's and a time picker's options, a navigation bar's
and a rail's destinations, a list's current row, and the tabs and radios of a `Tabs`, a `RadioGroup`
and a `SegmentedControl`, each read on its own inside its group (below). No item says yet where it
sits in its set ([#502](https://github.com/eQuantic/equantic-ui/issues/502)).

### Tab bars, radio groups, comboboxes and dialogs

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TabBar" src="src/eQuantic.UI.Primitives" -->

A tab strip, a radio group, a select's field and an open dialog reach the tree as what they are,
with the words the web gives them: `tablist`, `radiogroup`, `combobox`, `dialog` and `alertdialog`.

| `SemanticRole` | macOS (AppKit) | Android class | iOS (UIKit) | Where |
|---|---|---|---|---|
| `TabBar` | `AXTabGroup` | `TabWidget` | a group | a `Tabs` strip |
| `RadioGroup` | `AXRadioGroup` | `RadioGroup` | a group | a `RadioGroup`, a `SegmentedControl` |
| `ComboBox` | `AXPopUpButton` | `Spinner` | button, expanded or collapsed | a `Select`'s field, a `TimePicker`'s |
| `EditableComboBox` | `AXComboBox` | `EditText` | a text field, expanded or collapsed | a text field a listbox hangs from: the code editor's go-to field |
| `Dialog` | `AXGroup`, subrole `AXApplicationDialog` | `Dialog` | a group | an open modal `Overlay`, a `DatePicker`'s calendar |
| `AlertDialog` | `AXGroup`, subrole `AXApplicationAlertDialog` | `AlertDialog` | a group | a `Dialog` whose action is destructive |

- **A tab bar and a radio group are containers.** A reader lands on the bar or the group, hears its
  name when the author gave one (a `RadioGroup`'s label), and then each tab or radio in turn, with
  whether it is picked or checked; activating one runs the handler a tap runs. The keyboard is
  untouched: the bar is one Tab stop, and its arrows move the pick. The group itself takes
  no adjust gesture on any platform, as macOS's tab groups and Android's radio groups take none.
- **The combobox is the field a list opens from**: the pressable a listbox panel hangs from, as on
  the web, saying whether its list is open. A menu's trigger stays a button. A select's field and a
  time picker's are select-only, so they take each platform's own drop-down words, NSPopUpButton's
  `AXPopUpButton` and Android's `Spinner`, which TalkBack calls a "drop-down list". A text field a
  listbox hangs from takes the editable combo box's, below.
- **A dialog is an open modal layer**, named by its label; a destructive confirm is an alert dialog.
  AppKit itself describes the dialog's `AXGroup` as "group", so the subrole is what marks it a dialog.
  The layer an open menu, select or tooltip opens on Photon is no dialog and no stop: the web has no
  layer there. A date picker's calendar is a dialog, as it is on the web.
- **UIKit has no trait for any of the four containers.** It says a tab bar and a modal view with a
  property of a CONTAINER that is not itself an element, which the iOS bridge does not build, so it
  hears them as a group carrying the name.

#### A text field a list opens from

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

A text field a listbox hangs from is an **editable combobox**, the code editor's go-to field being one. It is named by its
label, holds its text as its value and says whether its list is open, in Core-AAM's words for a combo box a
person types into: NSComboBox's `AXComboBox`, which VoiceOver calls a "combo box", and Android's `EditText`.
The option the keyboard is on is announced from the field as it moves, as a web reader follows the field's
`aria-activedescendant`, and again when the list opens. VoiceOver hears it, on macOS and on iOS. TalkBack does not
yet: Android reads a change only from a live region's node, and the field's node carries its own text.

## Status

The native suite pins the engine's behavior with **120 committed golden images** (component pairs
light+dark, mid-drag sheet states, texture coverage) alongside the unit and host suites. The
window runs the write-once showroom with real text, icons, menus and gestures on macOS, iOS and
Android shells. Current scope fence: the Android shell does not decode images yet, so there `Image`
renders its placeholder surface.
