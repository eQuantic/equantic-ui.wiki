# Localization

> 🌐 This page in: **English** · [Português](Localization-pt-BR) · [Español](Localization-es) · [Français](Localization-fr) · [Deutsch](Localization-de)

Multi-language in eQuantic.UI follows one law: the developer localizes with **what .NET itself
offers**: `.resx`, the strongly-typed accessor, `CultureInfo`. It never sees a JavaScript
catalog or a framework DSL. The full design (Track L: how `eqc` bridges `ResourceManager` into
the browser, per-culture catalogs, the formatting subset, the honest fences) lives in the repo at
`docs/I18N-PLAN.md`. This page documents what is **shipped today** and what is still design.

## Shipped

### The SDK's own strings live behind one seam

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Components never hardcode a user-facing string. Every built-in label (the toggle announcements a
screen reader hears ("Checked", "On"), the dismiss affordances, the search placeholder, the code
editor's find bar) reads `SdkStrings`, a static class of properties (never consts: a const crosses
assemblies by VALUE, and inlined call sites would keep announcing the build machine's language after
the seam learns cultures). That seam is resx-backed today: each property reads `SdkResources`, an
ordinary Designer accessor. On the web `eqc` rewrites the accessor into a lookup in the culture
catalog the shell inlines, so the same property answers from a satellite assembly on the server and
from JSON in the browser.

An app with **zero** resx of its own is already localized by it: the SDK's keys join the catalog of
every culture the app emits, so a screen reader hears "Marcado" on a pt-BR page nobody translated.

**Which languages ship, and how to ship fewer.** The SDK's strings are translated to `es`, `pt-BR`
and `pt` today, `pt` being European Portuguese, which every Portuguese culture but Brazil's
falls back to (`pt-PT`, `pt-AO`, `pt-MZ`…) as .NET walks a culture to its parent (*since
0.2.0-preview.67*). They travel INSIDE the package as satellite assemblies
(`lib/net10.0/<culture>/eQuantic.UI.Components.resources.dll`, about 8 KB each): one package
carrying its languages, the way Roslyn and the test platform ship theirs, rather than a package per
language. An app that wants only some of them does not need a different package, because .NET
already owns that decision:

```xml
<SatelliteResourceLanguages>en</SatelliteResourceLanguages>
```

Measured on a consumer of the published package: without it the app's output carries `es/` and
`pt-BR/`, and `pt/` too from 0.2.0-preview.67; with it, none of them. The one place it does not apply is a PROJECT reference: this
repository's own samples keep the satellites either way, because the property filters what arrives
through a package.

### Photon windows adopt the machine's locale at launch

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

A GUI process launched from Finder carries no `LANG`/`LC_*`, so .NET starts invariant even on a
pt-BR machine. The shells resolve the platform's locale truth before the first frame:
`NSLocale.preferredLanguages[0]` as the UI culture and `currentLocale` as the format culture on
Apple (the same split .NET models as `CurrentUICulture` vs `CurrentCulture`), `Locale.getDefault()`
feeding both on Android, and `PhotonCultureController` copies the pair onto the process statics,
repainting on a later `Apply` exactly as the theme controller repaints on a mode flip. Because
Photon runs real .NET with no transpilation, `ResourceManager` and satellite assemblies already
work there: a native app localizes today with ordinary resx.

### The build writes the accessors

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticResourceAccessors" src="src/eQuantic.UI.Sdk" -->

A `Strings.resx` is all an app writes: the build writes `Strings.Hero_Title` and its siblings, the class
Visual Studio's designer would write, so no `Strings.Designer.cs` is kept, committed or compared in CI.
It is MSBuild's own generator, in the root namespace followed by the file's folder
(`MyApp.Resources.Strings`), with one property per key: a key that is no identifier has what it cannot
hold turned into `_` (`Hero.Title` becomes `Hero_Title`). A culture's file (`Strings.pt-BR.resx`)
carries no keys of its own and gets nothing. The browser reads the same catalogs whether the class was
written by the build or kept by hand, so deleting a Designer changes no page. A `.resx` with a
`Strings.Designer.cs` beside it keeps it, and so does a project on either SDK, web or native.

### A page carries only the strings it reads

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="PageIndexFile" src="src/eQuantic.UI.Compiler" -->

A page's document inlines the strings its own modules read, and its layout's, not the whole catalog:
the shop's pages carry none of the back office's words, and a test can say a word is absent from a
page. eqc writes, beside the catalogs, which strings each page reads through the modules it reaches
(`page-strings.json`), and a client navigation's payload brings the next page's. A catalog holds only
what code the browser runs reads, so a string only server code reads (an email's subject) never ships.
The SDK's own catalog rides every page whole, since the components the runtime carries read it. Nothing
changes in what an app writes: a page the build did not index gets the whole catalog, and a key the
browser was not handed is fetched with the rest of its catalog before it is reported missing.

### A page speaks resx on the web, end to end

*Since **0.2.0-preview.26***  <!-- eq:since 0.2.0-preview.26 symbol="ResourceAccessorStrategy" -->

Track L's M0: an app writes localization exactly as any .NET app does: a `Resources/Strings.resx`
plus `Strings.pt-BR.resx`, the ordinary accessors (which the build writes), `string.Format(Strings.Greeting, name)`,
and the page answers in the request's culture on BOTH halves of the web target.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  participant R as Runtime
  B->>S: GET /page + Accept-Language
  S->>S: pick catalog (exact, parent, neutral)
  S-->>B: shell + window.__EQ_CULTURE__
  B->>R: boot installs culture
  R->>R: hydrate with the SAME strings
```

The pieces, mirroring the theme bridge shape for shape:

- **`eqc` rewrites accessors, never inlines them.** `Strings.Hero_Title` compiles to
  `$eq.str("Strings", "Hero.Title")`, because inlining would bake the build machine's culture into the
  bundle. Detection is by SHAPE (the Designer's static `ResourceManager` + `Culture` properties),
  so any resx anywhere in the project works, whatever the developer named it.
- **The build emits catalogs from the keys the app actually uses.**
  `wwwroot/_equantic/strings/neutral.json` plus one `{culture}.json` per authored variant, each
  FLATTENED against the .NET fallback chain at emit time: the server picks a file, it never merges.
- **The server inlines the answer.** `UseRequestLocalization` (the APP wires negotiation, the SDK
  only reads what the middleware set) drives `<html lang>` and a `window.__EQ_CULTURE__ =
  { name, formatName, format, strings }` shell slot; boot installs it BEFORE hydration, so the client
  resolves exactly the strings the server rendered. `format` is the format culture's own
  `NumberFormatInfo` and `DateTimeFormatInfo`, written from .NET on every page, whether or not the app
  has a string to translate: the browser writes every number and date, and names every month of a
  calendar, from it (*Since 0.2.0-preview.61*). A named culture's `format` is not written into the document: it travels in a file the
  shell links, `/_equantic/shell/culture.<name>.<hash>.js`, the same for every page in that culture, so the browser
  downloads it once and caches it (*Since 0.3.0-preview.2*). It carries the calendar a date's numbers are counted
  in, measured from .NET's own, so th-TH writes and reads the Thai Buddhist years, fa-IR the Persian
  calendar's and ar-SA Um Al Qura's as .NET does (*Since 0.2.0-preview.69*). A month grid counts in that
  calendar too: `Calendar` and `DatePicker` show, title and page the culture calendar's month, and
  `CultureCalendar` answers a day's year, month and day in it (*Since 0.2.0-preview.73*). A day's column is
  headed with the culture's SHORT day names, CLDR's short width from the table the SDK carries ("dom." in pt-PT, "Su"
  in en-US, "So." in de-DE), the same on every host, Windows included (*Since 0.2.0-preview.80*), which the format
  data carries too: the abbreviated ones are whole words in pt-PT and do not fit
  (*Since 0.2.0-preview.75*). `Intl` has no short width, so a culture switched in the browser while its data
  could not be fetched (no network, a server down) heads the columns with `Intl`'s abbreviated names until the
  next request carries the data.
- **`string.Format` over an accessor is validated at build.** EQ2100 rejects non-string arguments,
  format specifiers and arity drift against the neutral resx, the M0 subset of the plan's D7.

### A page in Arabic or Hebrew reads right to left

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class Directionality" src="src/eQuantic.UI.Primitives" -->

The layout vocabulary already says start and end, never left and right: `EdgeInsets(Start, Top, End, Bottom)`,
`Positioned.Start`, `TextAlignment.End`, `MainAlign.Start`. So the same screen reads correctly in a language that
runs right to left, with nothing to write. The server writes `dir` beside `lang` from the request's UI culture,
which .NET says runs right to left or not, and a culture switch in the browser sets it again without a reload. The
web writes every start and end as logical CSS, so padding, positions and alignment mirror with that one attribute.

```csharp
// The page reads the way its culture does: nothing to write. A subtree that must read the other way:
Directionality(TextDirection.LeftToRight, new CodeBlock(snippet, "csharp"));

// A back link draws the glyph as it points in English: it turns where the page reads right to left.
var back = Icons.ChevronLeft;

// A glyph of the app's own that points somewhere says so, and turns the same way:
var own = new IconGlyph("back", "M15 6l-6 6 6 6", IconGlyphStyle.Stroke, MatchTextDirection: true);
```

A glyph that sets `MatchTextDirection` (Flutter's `IconData.matchTextDirection`) is drawn mirrored where its element reads right to left on the web. `Icons.ChevronLeft` and `Icons.ChevronRight` set it, so a back link draws `ChevronLeft` and it turns, with no test of the direction in the component. Inside a left-to-right surface (code, a sheet, a table) it stays as drawn, and Photon draws it unmirrored. A glyph from an icon pack does not set it yet (#1875): an app marks its own with `MatchTextDirection: true`.

Gestures and keys follow the direction the same way, with nothing to write on the web. A horizontal drag (a `Switch`, a `SwipeableRow`, a `Slider`, a column's resize edge) and a horizontal sortable list count "toward the end". The Left and Right arrow keys of `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` and `TreeView` mean previous and next in reading order. A horizontal `ScrollView`'s offset counts from the start. A component never picks a glyph or a sign from `context.TextDirection`: the web binds the direction where the element sits.

`Directionality` sets the direction of a subtree, and `context.TextDirection` reads it: the nearest
`Directionality`, or the culture's when there is none. The code editor, the code block, diagrams and spreadsheets
read left to right in every language, and a table keeps its columns left to right for now. Photon reads the
direction and lays out left to right: right-to-left text on the native track comes after 1.0.

### Switching language re-renders, it never reloads

*Since **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="ICultureController" -->

`ICultureController` is the app's hand on the LANGUAGE, a service like `IThemeController`, resolved
by interface name, so a component offering a switcher never learns which target answered. It
speaks BCP-47 **names**, never `CultureInfo`: the contract crosses to a browser where no such
type exists, and a name is the one currency .NET, the web and both mobile platforms share.

- **Web**: `setCulture` fetches the culture's catalog only when it is not already in memory,
  picking the file the way the SERVER picks it (exact → parents → neutral; the chain was
  flattened at build, so the lookup stays flat), and the format culture's data from
  `/_equantic/culture/{name}.json` (*Since 0.2.0-preview.61*), swaps them, and re-renders through the same
  scheduler `SetState` uses. State survives; only changed text is touched. The switch also
  outlives the page: the controller writes ASP.NET's **own** culture cookie, in ASP.NET's own
  format, so the next request arrives already translated.
- **Catalogs**: the page names the catalogs the build wrote, so a switch to a language with none of
  its own goes straight to its parent or to `neutral.json`, with no request that could not succeed.
- **Server Actions**: every call names the culture its page is in, in the `culture` and `ui-culture`
  query keys ASP.NET's own `QueryStringRequestCultureProvider` reads, ahead of the cookie and
  `Accept-Language`. So a handler answers a page at `/pt-BR/pricing` in Portuguese whatever the browser
  prefers, the app's `UseRequestLocalization` applies it, and a culture the app does not support is
  refused there, as any other.
- **Native**: `PhotonCultureController` realizes the same interface: the process statics change
  and the window repaints.
- **`CultureSwitcher`** is the built-in surface: a segmented control for two or three languages,
  a menu beyond that, lighting the active option by exact name then by language part (a page
  served as `pt-BR` must light a `pt` entry).

```csharp
new CultureSwitcher([
    new("en", "English"),
    new("pt-BR", "Português"),
    new("es", "Español"),
])
```

### A format specifier survives the trip

*Since **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="FormatSubset" -->

`{0:C2}` written once in C# prints **R$ 1.234,50** on a pt-BR page and **1234,50 €** on an es one
with SSR and client agreeing character for character, and a culture switch re-formats live with the
strings. The D7 subset: `N`/`F`/`P`/`C`/`D`/`E` with precision, the standard date/time letters,
custom digit and date pictures, and the bare `{0}` (which is NOT invariant in .NET, and is
not in the browser either).

The proof is the method: the pinned fixture is **generated from real .NET**
(`value.ToString(spec, culture)`, seven cultures chosen to disagree) and the transpiled runtime
must reproduce it byte for byte, a no-break space included. That direction catches every divergence
at build time. `Intl` and .NET read different ICU builds and lay a number out by different tables:
`Intl` writes ar-EG's own digits where .NET writes ASCII ones, a no-break space where .NET's currency
pattern has a plain one, and two digits for `N` where .NET reads three on ICU. So the browser draws
every number and date from the culture's own `NumberFormatInfo` and `DateTimeFormatInfo`, which the
server sends with the page, and `Intl` only lays out a culture switched to with no server to ask
(*Since 0.2.0-preview.61*).

What cannot agree is refused at build, never approximated: **EQ2100** rejects alignment and
out-of-subset specifiers in a resx template; **EQ2101** holds every translation's placeholders
against the neutral resx, so a pt-BR string asking for `{2}` where neutral has `{0}`/`{1}` fails
the build instead of throwing for Brazilian readers only.

Scope, stated plainly: the exact-agreement promise for STRINGS covers the cultures the app ships,
and a culture negotiated at runtime with no authored catalog degrades to the neutral strings. Its
FORMATS are the request's culture's whatever catalogs exist, written from the data the server sends,
deterministic and never browser-dependent; a page with no culture installed formats in the invariant
culture (*Since 0.2.0-preview.61*).

### Two cultures in one window

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class WindowCultureTests" src="tests/eQuantic.UI.Native.Engine.Tests" -->

The web half of this story is a request: one culture in, SSR and hydration agreeing. A window has
no request, so a switch there has three joints the web never has: the platform decides the initial
locale, someone copies it onto .NET's statics, and the tree has to REBUILD for the change to reach
pixels.

A component says none of that. The Studio sample's Language section is an ordinary
`CultureSwitcher`, which resolves `ICultureController` from the context and names no platform...
the same class the browser renders. Applying a culture writes both statics (D13's pair: resources
and formats are separate decisions) and repaints the window, so the switch lands on the next frame
with every bit of page state intact.

The screenshot path renders it both ways, which is what closed the milestone: with no argument the
window shows the MACHINE's pair (an English interface with Portuguese formats, on a Mac set that
way), and with `--culture pt-BR` it shows Marcado, Ativado, Planilha beside R$ 1.234,50.

> Writing the sample found the bug the tests could not: the host registered only the concrete
> controller, so a component asking for the INTERFACE resolved null and the switcher switched
> nothing. Two registrations, one instance. A capability nobody resolves in a real window is a
> capability that does not work.

### A new app is born localized

*Since **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="CountedTimes" src="src/eQuantic.UI.Templates" -->

`dotnet new equantic-app` scaffolds what this page preaches: a `Resources/Strings.resx` with
its `pt-BR` satellite and the ordinary Designer accessor, a `CultureSwitcher` on the home page,
and the whole story in one line, `string.Format(Strings.CountedTimes, _count)`. A developer's
first project answers in two languages before they have written any code, which is the cheapest
moment to learn that UI strings never get hardcoded. See [Getting Started](GettingStarted) for
the full scaffold.

### A crawler is told which URL is which language

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Translating a site and never declaring the translation group is how a localized site quietly ranks
against itself. One app-wide policy, `options.UseAlternateLinks(AlternateUrls.PathPrefix(), "en",
"pt-BR", "es")`, puts the whole `rel="alternate" hreflang` set plus `x-default` in every page's
head, with the reciprocity and absolute-URL rules enforced rather than left to the app. See
[Server Integration](ServerIntegration#hreflang-one-policy-every-page).

### The language rides the URL

*Since **0.2.0-preview.36***  <!-- eq:since 0.2.0-preview.36 symbol="UseCultureRoutes" src="src/eQuantic.UI.Server" -->

A public site wants every translation at its own address (`/pt-BR/pricing`) because that is the
only shape a crawler indexes as a translation and a reader can share. One declaration does it:

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseCultureRoutes("en", "pt-BR", "es"));   // the first one is served unprefixed
…
app.UseRequestLocalization();                  // ASP.NET's own middleware, already configured
app.MapUI();
```

Nothing in it is the SDK's own machinery. `UseCultureRoutes` fills the platform's
`RequestLocalizationOptions` from that list (default culture, supported cultures, and ASP.NET's
`RouteDataRequestCultureProvider` put first), and registers a `culture` route constraint, so every
page (a `[Page]` or a `MapPage<T>`) is also mapped at `/{culture:culture}/…`. From there:

- **`/pt-BR/pricing` renders in pt-BR**, and the segment wins over the cookie and `Accept-Language`:
  a URL naming a language is a promise about what the page says.
- **Every in-app href carries the language**: the author writes `/about` once and the server and
  the browser both emit `/pt-BR/about` while the reader is in Portuguese. A `Link`, a `TextRun` that
  links and a Markdown link alike (a run and a Markdown link *since 0.2.0-preview.60*: they kept the
  destination as written), and each in-app one is warmed on hover. Absolute URLs, protocol-relative
  ones (`//cdn…`), anchors and `mailto:` are left alone.
- **`/fr/pricing` is a 404**, not English under a French address: the constraint admits exactly the
  prefixes you named.
- **A bare `/pricing` asked for in Portuguese** (the cookie `CultureSwitcher` writes, or
  `Accept-Language`) is redirected (302) to `/pt-BR/pricing`, so what is seen, shared and
  bookmarked always names its language. The default culture keeps its bare URLs.
- **Switching language is a navigation**: `CultureSwitcher` goes to the same page at its other
  address, through the router, without a reload.
- **`hreflang` and `x-default`** come from the same map with no second declaration, and a
  `canonical` a page wrote by hand is localized on the way out, so it never points a crawler at
  the wrong translation.

An app that configures the middleware with the lambda overload (`app.UseRequestLocalization(o =>
…)`) builds its options inline and sees nothing from DI, so give it the same list there with
`o.UseCultureRoutes("en", "pt-BR", "es")`.

## Still design (Track L, `docs/I18N-PLAN.md`)

Satellites under NativeAOT are settled: an executable harness
(`scripts/verify-aot-satellites.sh`) publishes a native binary against the component library and
refuses to pass unless en/pt-BR/es all answer with the TRANSLATION, because a dropped satellite does not
crash, it silently answers English, so the check compares against expected translations.

Still ahead: per-page catalog splitting, plural forms beyond two, and `IHandleMetadata` re-running
on a culture switch. RTL and per-script font coverage are explicitly other tracks.
