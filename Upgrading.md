# Upgrading

> 🌐 This page in: **English** · [Português](Upgrading-pt-BR)

What a release CHANGED under you, version by version — the compile errors you will meet and the
one-line answer to each.

Every entry here was met by a real app upgrading, not derived from a changelog. A break that cost
somebody an hour and was never written down costs the next person the same hour.

Each entry opens with **what got simpler**, because a page that only lists breakage never says
whether the upgrade was worth taking.

---

## To 0.3.0-preview.4

**What got simpler.**
- **A field's focus is the object a button's is:** the text, number, money, date and search fields take `focusNode:` and `autofocus:`, a code editor and a sheet hold a `FocusNode`, and one manager decides every one of them on the web and on Photon, so a form puts the keyboard back in the field it refused with `_email.RequestFocus()` ([A field's focus is a node](Interaction#a-fields-focus-is-a-node)). (#1900)

### A field's and an editor's focus is a `FocusNode`

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

What told a field to take the keyboard, what heard it, and what an editor was asked with are the node's now:

| Was | Now |
|---|---|
| `TextEntry(…, autofocus: true)` | `Focus(autofocus: true, child: TextEntry(…))` |
| `TextEntry(…, onFocusChanged: F)`, `TextInput(…, onFocusChanged: F)` | `Focus(onFocusChange: F, child: TextEntry(…))`, the same around a `TextInput` |
| `CodeSurface(…, autofocus: true)` | `Focus(autofocus: true, child: CodeSurface(…))` |
| `editor.RequestFocus()`, and a sheet's, its formula bar's and its name box's | `editor.FocusNode.RequestFocus()` |
| `sheet.HasKeyboard` | `sheet.FocusNode.HasFocus` |

`TextInput`, `CodeEditor` and the others that had an `autofocus` keep it. A model of the app's own that implements
`ICodeSurfaceModel` or `ISheetSurfaceModel` holds a `FocusNode` in the place of `FocusVersion` and `FocusChanged`, and hears
its `Changed`.

**What an app sees change with no error:**

- An autofocus leaves the keyboard with somebody typing. A field shown while the person types in another used to take it, and now
  the app asks, with `RequestFocus()` on the field's node. It takes it from a button, whatever control asks, where
  `Focus(autofocus: true)` used to leave it with one of the same scope.
- `onFocusChange` hears the window lose the keyboard and have it back, around any control.

## To 0.3.0-preview.3

**What got simpler.**
- **A light and dark switch is right on every target:** a component reads the mode the app draws in as `context.AppMode` and is built again when it changes, whether the app, another part of it or the person's system changed it, so a switch keeps no field and guesses nothing ([A component shows the mode](DesignSystem#a-component-shows-the-mode)). A mode the app applied stands until the app applies another, `Apply(null)` follows the system again, and an iOS or Android app now obeys its own switch. (#2613, #2614)
- **The code editor finds by pattern and replaces:** the find bar takes match case, whole word and a regular
  expression in .NET's syntax, ⌥⌘F (Ctrl+H) opens it with a replace field, and replacing every match is one undo step,
  on the web and on Photon ([Code Editor](CodeEditor#find-by-pattern-and-replace)). An app that draws a `CodeEditor`
  writes nothing for it. (#1120)
- **Text follows the person's size as each design language states it:** a role says how it grows (`TypeScaling`: the platform's own curve, a growth with a ceiling, or a table of sizes), and the web follows the browser's text size with no script ([How a role grows](DesignSystem#how-a-role-grows-with-the-persons-text-size)). An app that states no style of its own writes nothing. (#343)
- **A press stands where you put it on the web:** a `Pressable` inside a `Positioned` is at the offset you gave, at every
  edge, and a `Box` around one is as tall as what the press holds, as on Photon. (#2763)
- **A card is grabbed by any part of it:** on the web a `Sortable`, a `DragItem`, a `Draggable` or a recognizer of the app's
  own follows a mouse that starts on a picture or a link. The browser used to take that press for a drag of its own. (#2757)
- **A page never names what the browser does not have:** the build refuses a type of an SDK package the browser has
  nothing of, at the line that names it, where the page was drawn by the server and stopped in the browser. (#2552)
- **A rectangular array works in a page:** `int[,]` and every higher rank hold each element, read and write it by its
  indexes and answer `Length`, `Rank` and `GetLength` as .NET does. (#2651)
- **A Photon app composes its own components without `new`**, as a web app does, and those of the projects it references, so a file both apps share reads the same in each. A `[FormModel]` class gets its form there too ([In a Photon app too](DeclarativeSurface#in-a-photon-app-too)). (#2744)
- **A dialog of your own starts and ends where it should, with one word:** `Focus(autofocus: true)` around any control says where a layer starts, and the web and Photon give the focus back by the same rules, to the button now in the place of one the dialog deleted or disabled too ([A layer starts where `Focus` says](Interaction#a-layer-starts-where-focus-says)). (#1899)
- **A sheet computes 113 functions, named in the page's language:** `FormulaCatalog.Standard` adds statistics with
  conditions (`SUMIFS`, `COUNTIF`), text, dates (`EDATE`, `NETWORKDAYS`) and lookups (`VLOOKUP`, `XLOOKUP`, `INDEX`) to
  the first 42, and a person in Brazil types and reads `=SOMA(1,5;2)` where the cell holds `=SUM(1.5,2)`, on the web and
  on Photon ([Formulas](Formulas#the-other-tiers)). A sheet with `new FormulaCalculator()` writes nothing for it. (#989)
- **A list, a tree or a table's cell is one factory call:** `ListItem(name, address, leading: Avatar(name))`,
  `ListView(count, 44, RowFor, overscan: 5)` and `TreeView(roots, width: SizeValue.Fixed(240))`, where a screen wrote an
  initializer. (#2145)
- **A value behind an interface reaches its component:** an interface marked `[NotAService]` is an argument like any other, in the factory and in the browser, where the container used to be asked for it ([An interface that is a value](Capabilities#an-interface-that-is-a-value)). (#2070)
- **A table's text stays in its column:** what a `DataTable`'s cell or heading draws past its column is cut at the
  column's edge, on the web and on Photon, where it used to run over the next column in a narrow window. A menu, a list or
  a tooltip opened in a cell still shows whole
  ([What does not fit its column is cut](ListsAndData#what-does-not-fit-its-column-is-cut)). An app writes nothing for it.
  (#2681)
- **A table is read whole on a phone:** a `DataTable` wider than its room scrolls sideways, headings and rows together, on
  the web and on Photon, and a flexible column keeps a least width instead of shrinking to nothing
  ([A table wider than its room scrolls sideways](ListsAndData#a-table-wider-than-its-room-scrolls-sideways)). An app
  writes nothing for it. (#2722)
- **A flexible grid column with a least width:** `GridTrack.Flex(1, min: 320)`
  ([A flexible column that keeps a least width](LayoutLinksAndOverlays#a-flexible-column-that-keeps-a-least-width)).
  (#2722)
- **A reader follows the caret through long code:** TalkBack and Narrator are handed a code editor's whole text and read the line, the word or the character the caret moved over wherever it stands ([A reader follows the caret through long code](Photon#a-reader-follows-the-caret-through-long-code)), and on Android a slider, a combobox and a field nobody is editing say their value again beside their name.
- **An iPhone reads what the app states about itself:** a fact on `builder.Bundle` reaches the phone's Info.plist as it
  reaches a Mac's, over the name and the version .NET for iOS writes by itself, and the compiler names the line that
  states one only a Mac reads ([Photon](Photon#what-an-iphone-reads-of-it)). (#878)
- **A native app states its id once:** `EqBundleId` reaches the Mac, the iPhone and Android, and an app that states none
  builds on each of them ([One id on every platform](Photon#one-id-on-every-platform)). (#2798)
- **A page keeps its navigator, or an editor's controller, in a field:** an object each side makes for itself stays with
  the side that made it, where it crossed with what the page loaded and stopped the page from starting
  ([An object each side makes stays with it](ServerIntegration#an-object-each-side-makes-stays-with-it)). (#2771)
- **A class of your own in a page that loads data:** the browser's object keeps its methods and what its constructor gave it,
  the lists it keeps among them, and is given what the server loaded, where the first method that read one threw
  ([A class of your own comes back as it was](ServerIntegration#a-class-of-your-own-comes-back-as-it-was)). (#2922)
- **An iPhone app that has an Info.plist of its own keeps both sides of a list:** the schemes it answers to, the ones it
  asks about and what the device must have are the file's and the ones the app states in C#, where the app's used to
  replace the file's ([Photon](Photon#an-iphone-app-that-has-an-infoplist-of-its-own)). (#2658)
- **`UseNetworkStatus()` works on Android:** the app has the permission, and starts
  ([Capabilities](Capabilities#the-networks-state-asks-nobody)). (#2689)
- **A test reads whether a button is on:** `Announcement.Selected` answers for a button that toggles, a filter chip or
  a `Pressable` whose `selected` is stated, where it was always null, and `PhotonTester.Semantics` lists what Photon
  announces, where VoiceOver, TalkBack and Narrator now hear that state too ([Testing](Testing#whether-a-button-is-on)). (#2624)
- **A Photon frame costs what it paints:** each draw shades only the pixels its command can reach, where it shaded the whole surface, on Metal and on Vulkan alike. An app writes nothing for it. (#2608)
- **A button's kinds are the theme's to state:** `ButtonTheme.Container` holds the whole look of each variant, at rest, hovered, focused, pressed and disabled, with colours that name the theme's roles, and `MaterialTheme` draws Material's filled, tonal, outlined, text and elevated buttons ([A part's whole look](DesignSystem#a-parts-whole-look-and-a-buttons-recipes)). (#2568)
- **A class draws one declaration:** a value that comes from data, an image's address above all, no longer draws with another style's rule or lends it its own, on the server and in the browser alike ([A class draws one declaration](Styling#a-class-draws-one-declaration)). An app writes nothing for it. (#1947)
- **A button, a checkbox, a chip, a pressable or a link is one call:** `Button("Save", onPressed: Save, disabled: !valid)`,
  `Checkbox(any, ToggleAll, "Select all", indeterminate: some)` and `Link("/docs", title, keepsPosition: true)`, where a
  screen wrote an initializer. (#2143)
- **A scaled drawing keeps every row:** an `Icon`, a `Vector`, a `Drawing` and a field's text are rasterized on the device pixels they are drawn on, where a scale around them, or a box of a fractional size, repeated or lost a row and every edge stepped on the same line. On a Mac and an iPhone a field's words also rise by up to a point, to the line a `Text`'s stand on. An app writes nothing for it. (#2430)
- **A box's own blur is drawn on every target:** `BoxStyle.Blur` was drawn in a browser alone, and a native window showed the same box sharp. Photon draws it now, to the radius the browser draws ([A box's own blur](Styling#a-boxs-own-blur)). An app writes nothing for it. (#2914)
- **A scroll view opens where it is told and stays where it stands on every target:** `ScrollView.Offset` is where a view
  starts, and one built again with another offset stays, whether or not the person has scrolled it. (#2641)
- **A `ref` and an `out` are the caller's variable in the browser:** a constructor, a lambda, a delegate and an extension
  over `ref` write it as a method does, at once and by every name it has
  ([Supported features](SupportedFeatures)). An `in` reads that variable too, and no longer the value it had when the call
  was made. An app writes nothing for either. One call stops the build now (EQ2008), where it answered another value than
  .NET: a struct's method handed the variable that struct is a member of, `box.Cell.Both(ref box)`. Hand it a local and
  assign it back. (#2652, #2960)
- **A test draws what the page loaded after a tap too:** `ComponentTester` keeps a page's server data through the frames
  that follow, by the rule the browser follows, where a stateless component went back to its defaults. A test that
  asserted those defaults after a tap now reads the data ([Testing](Testing#a-tap-changes-the-page)). (#2726)
- **What a class library's base loads reaches the browser:** a component of the app may derive from a class of a library
  that loads on the server, or place one, where the browser drew the base's defaults over what the server had drawn, and
  the build said nothing ([What a base of it loads](BuildFlow#what-a-base-of-it-loads)). An app writes nothing for it. (#2958)
- **A picture drawn with no window has the window's layout:** `--Eq:Photon:ScreenshotPath` leaves the room a desktop window
  leaves for its controls, so a toolbar under `WindowChrome.Unified` stands in the picture where it stands in the
  window. (#2733)
- **A Photon app open for days moves as it did when it opened:** the time of a frame keeps its precision, so a glide, a
  loop and a scroll that settles are as even after a week as in the first minute
  ([the time of a tick](Capabilities#the-time-of-a-tick)). (#2674)
- **A chord with Option answers on a Mac:** `Shortcut(child, new KeyChord("c", KeyModifiers.Command | KeyModifiers.Alt), Copy)`
  answers ⌥⌘C on the web and on Photon, whatever Option makes the key type, where the press was compared by that
  character, `ç` or `©`. A second `Shortcut` written for that character can go. On the web a chord with a
  punctuation key answers on a US keyboard, and on another one where Option types that character. (#2629)
- **A menu, a list or a hint is whole wherever it opens:** it takes the side of its control where the window has room, and
  scrolls what it holds where neither side has enough, on the web and on Photon. On the web it is drawn over the whole
  page, so a row that scrolls, a box that clips and a raised card no longer cut or cover it
  ([An open panel stands where it has room](LayoutLinksAndOverlays#an-open-panel-stands-where-it-has-room)). An app writes
  nothing for it, and a list that has to be short says so with `MaxHeight`. (#2696, #2738, #2806)
- **A list a page hands a component that loads is one list in the browser too:** what a component with a server
  prefetch adds to the list its page handed it is in the page's list, as it was already in a component that loads
  nothing, and two components that show the same loaded list each hold their own
  ([Whose list it is](ServerIntegration#whose-list-it-is)). Code that added the item to the
  page's list again, in a callback, adds it twice now: take that line out. (#2942, #2943)
- **A value brings what it was given, and computes the rest:** a page's state, a Server Action's answer and a topic's
  payload leave out the members a record or a struct of the app's own computes, so a list of a thousand rows with a
  `Total` no longer writes a thousand totals into the page
  ([What a value computes stays behind](ServerIntegration#what-a-value-computes-stays-behind)). An app writes nothing for
  it. (#2357)
- **A derived record arrives whole:** a `long`, a `decimal`, a date or a record declared on its base reached the browser as
  the text the server had written, so adding to it joined two texts. (#2980)
- **A sheet of Excel's size loses no cell and copies at once:** `SheetController.Insert` answers `false` where it would push
  a cell off the last row or column, as Excel refuses it, and a copy of the whole sheet costs what the sheet holds, not what
  it spans ([the sheet's commands](ListsAndData#inserting-deleting-and-copying-at-excels-size)). (#2268, #2269)
- **A code editor completes C# from its project:** the package `eQuantic.UI.Code.CSharp` puts Roslyn behind a `CodeEditor`,
  with the types of the project's other files, signatures and documentation, in an app published trimmed or in a single
  file too ([C# in the Code Editor](CodeEditorCSharp)). (#2933)
- **The same file explains the code and leads to where it is written:** handed to the editor's other parameters, a
  `CSharpFile` answers its hover, signature help, definitions, references, symbols and folds, across the project's files
  ([What it says about the code](CodeEditorCSharp#what-it-says-about-the-code)). (#2934)
- **An option you have not met is where you would look for it:** in `AddUI` a switch is a property, a feature is `Use…`, a
  list is `Add…` or `Allow…`, and the settings of one thing are `Configure…`, with one way to say each
  ([How each option is written](ServerIntegration#how-each-option-is-written)). (#2367)
- **A deployment is configured, not built:** the switches, the theme's cookie, a Tag Manager container's environment and the
  image optimizer are read from `Eq:UI`, `Eq:ThemeCookie`, `Eq:Gtm` and `Eq:Images`, so staging and production run the
  same build, and a value a setting cannot take stops the app at start with the name of its key. (#2367)
- **An icon is drawn at the size its design states:** `Icon(Icons.Search, 18)` draws 18dp on every target, where any size
  but 16, 20, 24 and 32 failed the build or threw, and so does a `Spinner`. `MaterialTheme` draws the icons of a button,
  of a chip and of a stepper at Material's 18dp, where it drew 20
  ([An icon at the size its design states](Icons#an-icon-at-the-size-its-design-states)). A `Vector` written only to escape
  the four sizes can be an `Icon`. (#2571)
- **A value answers in the browser whatever its members are called:** `ID`, `SKU` and a member with a `[JsonPropertyName]` came
  from the server as `undefined`, and what `[JsonExtensionData]` marks as text no browser could parse
  ([A member has the name its twin has](ServerIntegration#a-member-has-the-name-its-twin-has)). (#2988, #2990)
- **A page stops the work it asked the server for:** a Server Action takes a `CancellationToken`, as asynchronous .NET
  code does, and cancelling the one the page passes stops it on the server
  ([Stopping an action](WhereCodeRuns#stopping-an-action)). Such an action used to answer every call with an error, and an
  overload without the token written for that can go. (#3013)
- **An action's optional parameter keeps its default:** `Find("tea")` over `Find(string word, int page = 1)` sends 1, where
  it sent null. A request written by hand sends each argument that has no default: without one it is answered 400, where
  the action ran on null. (#3015)
- **What people upload is closed to other accounts:** the folder the server keeps it in is readable by the account that
  runs the app alone, where every account of a Linux machine could read it, and two accounts can run apps that take
  uploads on one machine ([Who can read the folder](Uploads#who-can-read-the-folder)). (#3009)

### The mode is read from the context, and `IThemeController` only applies one

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Apply(ThemeMode? mode)" src="src/eQuantic.UI.Primitives" -->

`IThemeController.Mode` goes, and a component that read it meets CS1061. It answered light on Photon before the
window opened, and nothing told a component when it changed. Read `context.AppMode` in `Build`, and drop the field
that kept the mode and the `SetState` that moved it:

```csharp
// was: private bool _dark = theme.Mode == ThemeMode.Dark;
//      …  SetState(() => _dark = !_dark);  theme.Apply(_dark ? ThemeMode.Dark : ThemeMode.Light);
var dark = context.AppMode == ThemeMode.Dark;
Button(dark ? "Light" : "Dark", onPressed: () => theme.Apply(dark ? ThemeMode.Light : ThemeMode.Dark));
```

- `Apply` takes a `ThemeMode?`: null ends the app's choice and follows the system again. A class of the app's own that
  implements `IThemeController` meets CS0535 until its `Apply` takes the nullable, and drops its `Mode`.
- An `IThemeController` registered on the server to answer a mode for each request becomes one line,
  `options.UseInitialThemeMode(http => …)` ([A mode for each request](ServerIntegration#a-mode-for-each-request)). The page's
  colours never asked that controller, and they follow this one.
- **What an app sees change with no error:** on Windows a mode the app applied used to be replaced the next time the
  system changed its own, and now stands. On iOS and Android it used to change nothing on screen, and now it is drawn.
  An app that wants the system's back says `Apply(null)`.
- `ThemeCookie.Resolve` asks for the cookie's name, and `SsrThemeController`'s constructor takes nothing.

Never choose a colour by `AppMode`: a `ColorToken` holds both modes.

### The code editor's `Search` is a `CodeSearch`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

What an app looks for in a `CodeEditor` says how it is read, so it is one value: the text, `MatchCase`, `WholeWord`
and `IsRegex`. `CodeEditor.Search` is a `CodeSearch?`, `SearchMatchCase` is gone, and `FindAll` and `FindNext` of the
controller take a `CodeSearch` where they took the text and the case:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", MatchCase: true) }
// was: new CodeEditor(source, "csharp") { Search = "total", SearchMatchCase = true }

editor.FindAll(new CodeSearch("total", MatchCase: true));
// was: editor.FindAll("total", matchCase: true)

editor.FindNext(new CodeSearch("total"), backward: true);
// was: editor.FindNext("total", backward: true)
```

⌘F, ⌥⌘F and the find's other chords are commands of the keymap now, so an app that kept one of them for itself inside
the editor binds it to `CodeCommand.None` in `KeyBindings`. (#1120)

### A type style states how it grows, and the type scale is a value

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

`TypeStyle.MaxScale` is gone, and `context.TypeScale` and `SystemSettings.TypeScale` are a `TypeScale`, no longer a number. You meet CS0117, CS1061 or CS1739 for `MaxScale`, CS7036 for a `TypeStyle.OfSize` that states no `scaling`, and CS1503, CS0029 or CS0019 where a number stands for a type scale.

```csharp
new TypeStyle(13, 18, FontWeight.SemiBold, 0, TypeScaling.Linear(1, 1.3f))   // was …, 0, 1.3f)
TypeStyle.OfSize(13, FontWeight.SemiBold, tracking: 0, scaling: TypeScaling.Linear(1, 1.3f)) // was maxScale: 1.3f, or left out
style.Scaling.Ceiling                                  // was style.MaxScale; a float?, null for none

context.TypeScale.Factor * x                           // was context.TypeScale * x
style.ScaledSize(context.TypeScale)                    // the size the text is drawn at
style.ScaledSize(TypeScale.Proportional(1.3f))         // was style.ScaledSize(1.3f)
style.AtWindow(width, TypeScale.None)                  // was style.AtWindow(width)

new SystemSettings { …, TypeScale = TypeScale.Proportional(1.3f) }   // was TypeScale = 1.3f
new ComponentContext(theme, TypeScale.Proportional(1.3f))            // was (theme, 1.3f)
new MarkupHost(theme, TypeScale.Proportional(1.3f))                  // was (theme, 1.3f)
WebRealizer.Lower(node, theme, TypeScale.Proportional(1.3f))         // was (node, theme, 1.3f)
MarkupHost.ForPage(theme, TypeScale.Proportional(1.3f))              // was (theme, 1.3f)
MarkupHost.Structural(theme, TypeScale.Proportional(1.3f))           // was (theme, 1.3f)
new VisualNodeComponent(node, theme, TypeScale.Proportional(1.3f))   // was (node, theme, 1.3f)
```

In a host built by hand, the platform's default is `TypeScale.None`, so `TypeScale = 1` of the settings above is `TypeScale = TypeScale.None`. `PhotonTester`'s `typeScale:` argument is still a number; its `TypeScale` property is a `TypeScale`. A text service of the native track takes a `TypeScale` in `Measure` and `Rasterize`.

**What answers differently.** Web text now grows with the browser's font size, and with the system's on Chrome from 146 and on Safari on iOS. `TypeStyle.OfSize` stopped at 1.3 when a call said nothing, and now takes its `scaling` with no default: write `TypeScaling.Linear(1, 1.3f)` to keep it. `MaterialTheme`'s roles have no ceiling. `PhotonTheme`'s roles grow by the handoff's pair, so a Display now grows 0.3 of the factor up to 1.15. No size is rounded to half a dp. On iOS the body takes Apple's Body style, so text with no size of its own is 17px there. A layout that cannot fit at a large text size overflows until #2479.

**Leave the root's font size alone.** The web writes type in `rem`, so an app whose own CSS sets `html { font-size: 62.5% }`, or any size other than the browser's, has all of the SDK's text follow it (every browser but Safari on iOS, which takes the unit from the body). Remove that rule, and size the app's own hand-written CSS in `rem` of the browser's size.

### A box around a press loses up to 4 px on the web

A `Pressable` was laid on a line of text there, so a `Box` with no height around one was as tall as that line, up to 4 px more
than the press (#2763). It is as tall as the press now, which is what Photon draws. An app that nudged a press back to its place,
an offset made smaller or a margin below zero, takes the nudge out.

In markup an app writes by hand with `HtmlElement`, a press beside a text or beside another press stands on a line of its own.
A `Row` around them puts them side by side:

```csharp
Row(gap: Space.S2, children: [ Pressable(first, OpenFirst), Pressable(second, OpenSecond) ])
```

### A page that names a type the browser does not have is refused

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HasARuntimeTwin" src="src/eQuantic.UI.Compiler" -->

`ApexChart`, `ChartJs` and `LottiePlayer` in a page's code fail the build with `EQ2004`, and so does every other type of
an SDK package that only the server has. Such a page built before, and it stopped in the browser at its first render.
Draw a chart with the [native charts](Charts), and read or build anything else of those packages in a `[ServerAction]`
or a `[ServerOnly]` member. The two chart wrappers and the player come back to pages with
[#2378](https://github.com/eQuantic/equantic-ui/issues/2378) and [#2379](https://github.com/eQuantic/equantic-ui/issues/2379).

- A type of the vocabulary that only a host uses is refused too, with `EQ2010`: `AbsentMotionSensor`, `DeepLinkRelay`,
  `OpenUrlPolicy`, `SystemSettings`, `SvgDocument`, `VectorPath`, `VectorSegment`, and a type test of a base the browser
  has no class of (`node is FlexNode`). Test for the node itself, `node is Row or Column`.
- A class of the app's over one of those types is refused where it says so (`class Player : LottiePlayer`). One that only the
  server draws is marked `[ServerOnly]`.
- A type test that narrows to one is refused too, `o is LottiePlayer` over an `object`, and so is one to `HtmlNode` or
  `RenderContext`, which the browser holds as plain objects: any value passed it.
- `ConfigureMetadata`, `ConfigureAssets` and `PrefetchAsync` stay on the server by themselves. A method of the app's that
  takes a `SeoBuilder` or an `AssetBuilder` is refused until it is marked `[ServerOnly]`. A field that holds one, or an asset
  such as `static readonly StylesheetAsset Sheet = new("/a.css")`, moves into the method that reads it: a field takes no mark.
- `CapabilityScope.Require`, `With` and `Current` are the host's, and a page's code that names one is refused with `EQ2010`. A
  page asks `context.GetService<T>()`.

### `Array.Clear` of a value typed `Array` fails the build

`Array.Clear(held)` over an `Array held` builds no more. It took every element out of the array, where .NET keeps its
length and leaves each element its type's default, and the type `Array` says neither how many dimensions the array has nor
what that default is.

```csharp
Array held = numbers;
Array.Clear(held);
// error EQ2004: 'Array.Clear' of 'held', a value of the type 'System.Array', has no JavaScript translation
```

**Migration:** clear it by a variable of the array's own type, `Array.Clear(numbers)`. (#2651)

### `Array.Clear` keeps the array's length, and `Array.Resize` leaves the old array

`Array.Clear(numbers)` emptied the array and leaves it as long as it was now, each element its type's default, as .NET
does. `Array.Resize(ref numbers, 5)` changed the length of the array itself, for every other name of it, and gives
`numbers` another array now, with the type's default for the new elements.

**Migration:** code that read `numbers.Length` as 0 after a clear reads the length it had. Empty a `List<T>` with its
`Clear()`, or assign `numbers = []`. (#2666, #2693)

### A write past an array's end throws

`scores[scores.Length] = 3` grew the array in the browser, where .NET throws `IndexOutOfRangeException`. It throws there
too now, and leaves the array as it was, whatever writes: `=`, `+=`, `++`, `??=`, an `out`, a `ref` or a member of the
element. A list's write behind `?.`, `list?[5] = 3`, throws `ArgumentOutOfRangeException` as `list[5] = 3` did.

**Migration:** a page that grew an array this way holds a `List<T>` and calls `Add`, or gives the variable a longer array
with `Array.Resize`. (#2886)

### A Photon app has factories of its own components

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

Nothing has to change: `new SettingRow(…)` still compiles, and can become `SettingRow(…)`. What an app may meet:

- **A component named like one of the SDK's**, a `Card` of the app's own, has a factory beside the SDK's. A call that fits both
  is CS0121, and one that fits the app's better now takes it. Say which with `UI.Card(…)` or `AppUI.Card(…)`, as in a web app.
- **`<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`** leaves the factories out of a Photon app too. In a web app it
  used to drop the checks `EQ3106` to `EQ3108` with them, and now leaves those on, so an app that has it may meet an error
  that was always there.
- **A web app whose components share no namespace** had no factory at all, and now has one of each, under the name of its
  assembly, so it may meet what the first point says.
- **A component with a `required` member its caller sets** has no factory in either kind of app, and is composed with `new`
  and its initializer. One was written for it and did not compile, CS9035
  ([A `required` member is set with `new`](DeclarativeSurface#a-required-member-is-set-with-new)).
- **A constructor that ends in a `params` collection** has a factory that may be called without it, as the constructor may.
  Its parameter is now optional, and a call that passes the collection reads as before.
- **A component marked `[Obsolete]` or `[Experimental]`** has a factory marked the same, in either kind of app. The mark was
  not carried, so an app that treats warnings as errors stopped in the generated file.

### A layer starts on `Focus(autofocus: true)`, and `InitialFocus` goes

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

`Button.InitialFocus` and `Pressable.InitialFocus` go, and code that set one meets CS0117. Wrap the control in
`Focus(autofocus: true)`, which any control takes, a link or a component of your own included:

```csharp
// was: new Button("Rename", onPressed: rename) { InitialFocus = true }
Focus(autofocus: true, child: Button("Rename", onPressed: rename))
```

- A `Dialog` still starts on its safe action, and asks nothing of you.
- **What an app sees change with no error:** on Photon a layer that closes while the focus is on a control outside it
  leaves the focus there, as the web already did. A dialog that opens as another closes, a wizard's next step, gives the
  focus back to what opened the first. A `Dialog` drawn in the flow (`InFlow`) takes no focus.

### A calculator of your own computes a step in `Recalculate`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`ISheetCalculator.Dependents` and `ISheetCalculator.Evaluate` are gone, and `Recalculate(SheetRecalculation step)` takes
their place: the calculator walks what the step wrote and hands each value over as it computes it, so a cell whose
references are computed can wait for the cells it reads. An app that passes `new FormulaCalculator()` changes nothing.

```csharp
public void Recalculate(SheetRecalculation step)
{
    var follows = Following(step.Written);             // was: Dependents(changed), which also sets Circular
    foreach (var cell in Circular) step.Hold(cell, SheetValue.FromNumber(0));
    foreach (var cell in step.Written)
        if (step.Owed(cell) && !follows.Contains(cell) && !Circular.Contains(cell))
            step.Hold(cell, Compute(cell, step.Document));
    foreach (var cell in follows)
        step.Hold(cell, Compute(cell, step.Document)); // was: Evaluate(cell, document) => …
}
```

Two duties were the document's and are the calculator's now: a cell of a cycle holds 0, and a cell the step wrote that
follows no other, a `=1+1` just typed, is computed too. `step.Owed(cell)` says a written cell holds no value yet, and
`step.Now` is the step's moment. (#2212)

### The sheet's clock is the document's

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SheetDocument.Now.set" src="src/eQuantic.UI.Sheet" -->

`SheetController.Now` is gone, and one clock answers the chord that types the date and the formulas `TODAY` and `NOW`:

```csharp
sheet.Document.Now = () => moment; // was: sheet.Now = () => moment
```

(#2212)

### A function of your own answers a `FormulaOperand`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public sealed class FormulaOperand" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaFunction.Evaluate` answers a `FormulaOperand`, a value or a reference. A lambda that answers a `SheetValue` stays
as it is, since a value converts. A method handed over by its name changes its return type (CS0407):

```csharp
static FormulaOperand Commission(FormulaArguments args) => SheetValue.FromNumber(args.Number(0) * 0.05);
// was: static SheetValue Commission(FormulaArguments args) => …
```

A range is still read whole by `Numbers(i)` and `Values(i)`. A parameter that is to take an expression over ranges too,
`=SPREAD(A1:A9*2)`, says so: `new FormulaParameter("numbers", Reading: FormulaReading.Values)`. A variable that holds a
function's delegate is a `Func<FormulaArguments, FormulaOperand>`, and `FormulaFunction` and `FormulaParameter` hold more
members, so a deconstruction of one names them all. (#2212)

### A function of your own that the catalogue now holds

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class VLookupFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard.With(function)` throws an `ArgumentException` where the catalogue already holds the name, and it
holds 71 more, `VLOOKUP`, `SUMIFS` and `TODAY` among them. Drop yours, or keep it in the place of the catalogue's:

```csharp
var catalog = FormulaCatalog.Standard.Without("VLOOKUP").With(mine); // was: FormulaCatalog.Standard.With(mine)
```

(#2211, #2212)

### A date before 1 March 1900 holds Excel's serial

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="March1900" src="src/eQuantic.UI.Sheet" -->

A cell's date is Excel's serial over its whole calendar, in which 1 January 1900 is 1, so a date from January or February
1900 holds one less than it did, and every later date holds what it held. A date before 1900, which Excel has no serial
for, stays the text that was typed. (#2212)

### A date or a time is typed in the shapes Excel reads

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

A cell read what .NET's `DateTime.TryParse` reads, and reads what Excel does. A year of two digits is of 1930 to 2029, so
`1/31/30` is in 1930 where it was in 2030, and `25:00` is a time where it was text. `1:30PM`, `January 31 2024` and
`Wednesday, January 31, 2024`, which .NET takes and Excel does not, are text: write `1:30 PM` and `January 31, 2024`. Code that
loads a sheet and holds the date itself writes it with `SetValue(cell, input, SheetValue.FromDate(date))`, which reads nothing
([the shapes](ListsAndData#a-date-or-a-time-in-the-shapes-excel-reads)). (#2212)

### A formula that names its own cell without reading it is calculated

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

`=IF(TRUE,1,B1)` in B1 holds 1, as in Excel, where it held 0 and was reported as a circular reference
([Formulas](Formulas#only-what-a-formula-reads-makes-a-cycle)). An app writes nothing for it. (#2212)

### A list's, a tree's and a table cell's knobs are arguments

```csharp
ListItem(name, address, onPressed: Open, leading: Avatar(name), trailing: Badge(3), selected: isOpen)
// was: new ListItem(name, address, onPressed: Open) { Leading = Avatar(name), Trailing = Badge(3), Selected = isOpen }
ListView(count, 44, RowFor, height: SizeValue.Fill, overscan: 5)
// was: new ListView(count, 44, RowFor) { Height = SizeValue.Fill, Overscan = 5 }
ListDetail(list, detail, onBack: Back, placeholder: nothing, listWidth: 320)
// was: new ListDetail(list, detail, Back) { Placeholder = nothing, ListWidth = 320 }
TreeView(roots, openKey, Open, loadChildren: Load, label: "Files", width: SizeValue.Fixed(240))
// was: new TreeView(roots, openKey, Open) { LoadChildren = Load, Label = "Files", Width = SizeValue.Fixed(240) }
```

`ListItem`'s six knobs (`Leading`, `Trailing`, `LeadingWidth`, `SubtitleLines`, `Selected` and `Disabled`), `ListView`'s
`Width`, `Height` and `Overscan`, `ListDetail`'s `Placeholder`, `ListWidth` and `TwoPaneFrom`, `Navigable`'s `Label`,
`Role`, `HasHeaderRow`, `ActiveCell` and `OnTextSearch`, `TableViewCell`'s `Rows`, `Columns`, `Role`, `Selected`,
`Current` and `Glide`, and everything `TreeView` took after its style are read-only. Each constructor takes them as
optional parameters after the ones it had, and its factory mirrors them, so a positional call compiles unchanged. The
properties that were already constructor parameters, `ListItem.OnPressed` or `Navigable.Rows`, are read-only too. An
initializer that set one no longer compiles, with CS0200 for five of them and CS0272 for `TreeView`, whose setters stay
private: pass it by name instead. (#2145)

### On a wide window, a list-detail's open item is a level-2 heading

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

A `ListDetail` on a wide window had two level-1 headings, one for each pane. The list's title is the only one now, and the
title of the open item is an `h2` on the web and a level-2 heading on Photon. Nothing is drawn differently and nothing
stops compiling. A test of yours that looks for the open item's title at level 1 beside a titled list looks for it at
level 2. On a phone, and where the list has no title, it is still level 1.

A list-detail under a bar of your own that names the screen says so: `ListDetail(…, headingLevel: 2)`
([One title names the screen](Components#one-title-names-the-screen)). (#2675)

### A field's formatter is an argument

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

`TextInput.Formatter` and `FormInput.Formatter` are read-only, and a screen that set one in an initializer meets
CS0200. Pass it: `TextInput(cpf, Changed, "CPF", formatter: _mask)`, as the factory already took it.

A component of the app's own that takes one of the SDK's interfaces that are values, `IAppTheme` or
`ITextInputFormatter`, is now handed it by whoever draws it, and its factory asks for it. The server and Photon used to
fill it from the container when the app registered one. A required parameter fails to compile at the factory's call until
it is passed, and one with a default (`Editor(IAppTheme? theme = null)`) is null there with nothing said, so look for
those. A component reads the theme it is drawn in from `context.Theme`. A page still gets what the app registers.

A page written as DOM is now handed the services its browser code reads, where it got `undefined`. A method that only
the server runs counts as browser code until it says otherwise: a page whose helper reads a repository only the server
can build fails with EQ2116. Mark the helper `[ServerOnly]`, or read the service in `PrefetchAsync` or a `[ServerAction]`.

### A cell that drew past its column on purpose is cut

A mark or a picture an app placed past its cell's edge, over the next column, is no longer drawn there. Put it in the
column it covers, or give its own column the width. A control's touch target ends with its cell too. A box of your own with
`Clip = true` no longer cuts a menu or a tooltip opened inside it on the web, as it never did on Photon. (#2681)

### A model behind a `CodeSurface` answers its whole text

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="WholeReading ReadWhole()" src="src/eQuantic.UI.Primitives" -->

A class of the app's own that implements `ICodeSurfaceModel` meets CS0535 until it answers `ReadWhole()`: its whole text,
where the selection stands in it, and which spans of it no row draws. One whose `Reading` is already the whole text
answers that:

```csharp
public WholeReading ReadWhole() => WholeReading.Of(Reading);
```

- `SemanticNode` carries it as `Whole` when a node's value is only a part of it. Code that takes a node apart by position
  meets one more.
- `FieldEdits.Edited` goes. `FieldReading.Between` says what a field's text and caret did between two frames, over the
  whole text.

### Four capabilities wait for their APIs

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

`UseMicrophone`, `UsePhotoLibraryAdd`, `UseContacts` and `UseNotifications` are gone from `builder.Capabilities`, and
`Use(DeviceCapability.X, …)` for those four fails the build with `EQ3008`. They wrote a permission no API of the SDK
used, which App Review and Google Play both reject. Remove the line: the declaration comes back with its API. An app
whose own platform code uses one states the permission itself, as
[Capabilities](Capabilities#a-capability-waits-for-its-api) says. (#779)

### A fact only a Mac reads is named in a phone app

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

`Category`, `MinimumSystemVersion` and `Agent` of `builder.Bundle` now bring .NET's `CA1416` in an iOS or Android build,
which never read them. Where one `Program.cs` serves a Mac too, put the call under `if (OperatingSystem.IsMacOS())`: the
Mac's Info.plist still has it, and the phone's manifest does not. A key stated by name that an iPhone leaves out, one of
the Mac's or one the project's file settles, brings [`EQ3009`](Diagnostics) in an iPhone's build, and the same guard
answers it. A build that treats warnings as errors fails on the line until then.

The build now reads that guard for every fact on `builder.Bundle`, URL schemes included. A line under
`if (OperatingSystem.IsIOS())` was in the Mac's Info.plist as well, and no longer is: take it out of the `if` when both
need it. (#878)

### A native app has one id

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

- **`EqBundleId` and `ApplicationId` with different values**, one that differs in the case of a letter included, stop the
  build with [`EQ4014`](Diagnostics). Keep the one your app has in its
  store. An app that is known by one id on the Mac and by another on a phone states `EqBundleId` alone, once for each, the
  phone's with a `Condition`: `Condition="$(TargetFramework.Contains('-ios'))"`, or `'-android'`. The
  Mac's has none and comes first.
- **An app that stated only `ApplicationId`** now has that id on the Mac too, where it had the default. If the Mac's app was
  given to anyone under the default, state both ids as above, the default being the Mac's.
- **An app that states none** may have another default. Android's was the assembly's name (`Gate` was the package
  `Gate.Gate`) and is `com.equantic.gate`. The Mac's keeps small letters, digits and dots alone, so `com.equantic.my_app` is
  now `com.equantic.myapp`, and so for a `-`, a space or a letter with an accent, and a part that starts with a digit or is
  a word of Java has `app` before it. Set `EqBundleId` to the old one if the app was given to anyone: under another id it is
  another app, with none of the settings, the keychain items and the permissions of the first.
- **A build that is not Debug, for a phone or a Mac, warns when the app states no id** ([`EQ4015`](Diagnostics)). Set
  `EqBundleId`. A build started with `-warnaserror` stops until then.

### A page fills in no object of the browser's on the server

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandUse" src="src/Shared" -->

A page with a `PrefetchAsync` that keeps a node, the navigator, a form's or an editor's controller, or another such object
of the SDK in a field no longer sends it with its data: the browser starts with the one its own code makes. Where
`PrefetchAsync` or a `[ServerOnly]` member writes into one, the build fails with [`EQ2117`](Diagnostics), since the browser
would never see it. Load into a field of its own, and hand it to the object in `Build`:

```csharp
// was: _form.Set("name", await LoadNameAsync());               in PrefetchAsync
_name = await LoadNameAsync();                                // in PrefetchAsync: a string? field, which crosses
if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);  // in Build, on both sides
```

The server runs `Build` before the prefetch as well, with `_name` still null. A record of the app's own that is always
given one, `record Entry(string Title, VisualNode Icon)`, stays behind too. Keep the data in a record that is given no
node, and draw the node in `Build`. (#2771)

### A base in a class library is held to the app's rules

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

What a library's component carries is read as the app's is now, so a build may name, in the library's own file, what it
left unsaid: a server value it cannot follow ([`EQ2114`](Diagnostics)), or an object each side makes for itself that
`PrefetchAsync` fills in ([`EQ2117`](Diagnostics)). It names a line of the app's page where the page loses a server value
that a member of the library's answered. The change is the one the app's own page takes.

A component or a record that derives from a type of a package with no source fails the build with
[`EQ2004`](Diagnostics), and so does the browser's code where it names any other class that does. The module named a base
nothing wrote, and the page stopped as it loaded: reference the project the base is written in, or use the class on the
server alone, which builds as it did.

A deployment that copies chosen files of `wwwroot/_equantic` takes `hydration.json` with the modules. `dotnet publish`
does. (#2958)

### A prefetch loads no object that keeps from the browser what it reads (EQ2021)

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class HeldObjects" src="src/eQuantic.UI.Compiler" -->

Compile error `EQ2021`, at the line of `PrefetchAsync` that gives a page an object of your own whose class keeps something no
public property shows, where code the browser runs reads it. Such a page drew the right thing from the server and lost it,
or threw, once the browser had it. A public property that shows it is enough:

```csharp
public sealed class Basket
{
    private int _seen;
    public int Seen => _seen;                        // new: what Said() reads crosses now
    public void See() => _seen++;
    public string Said() => $"seen {_seen} times";
}
```

Where the class should keep it, load what it is made from into a field, and make the object in `Build`. A field of an
interface of yours that the prefetch fills, and the browser reads, is refused too: declare the class. So is a Server
Action that answers with such an object: answer with a record of what the page needs, and make the object from it in the
browser.

A null or a default that `[JsonIgnore(Condition = …)]` left out of a page's data, or of a Server Action's answer, is sent now,
so the browser's object holds it. Leave a member out for good with `[JsonIgnore]` alone. The same goes for the JSON your own API
writes with `EqJson.Configure` or `EqJson.Create`, which also stops carrying what a value of the SDK works out from its own
members, `Rect.Right` say. (#2922)

### A capability the build cannot read fails the build

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

A capability chosen at run time, `Use(byMap ? DeviceCapability.Location : DeviceCapability.Camera, …)`, or one whose
reason is blank, now fails the build with [`EQ3003`](Diagnostics). The first wrote no permission and said nothing, and the
second stopped the app as it started. Declare each capability the app may use, with a constant reason. One held in a
constant of the app's own is read by its value now, so its permission is asked for. (#2708)

### What an iPhone app's own Info.plist lists is what it ships

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

An app whose `Info.plist` lists orientations turns the way its list says. The SDK's portrait used to replace the list:
take out of it the ones the app is not drawn for. What the file lists under `UIRequiredDeviceCapabilities` counts now too,
beside Metal, which used to replace it: take out what the app does not need, or a device without it is not offered the
app. (#2658)

### A button that toggles answers `Selected` in a test

`ComponentTester.Find` answered null for the `Selected` of a button that toggles, whatever its state. It answers the state
now (#2624), so a test that expected null of one fails, and expects what the button shows:

```csharp
Assert.True(tester.Find("Income").Selected);   // was: Assert.Null(…)
```

A button that toggles nothing still answers null.

On Windows such a button offers UI Automation's Toggle in place of Invoke, as a toggle button of the system does. A UI
Automation script that invokes a filter chip or a page of a `Pagination` toggles it instead. VoiceOver and TalkBack hear that a
button is selected, and say nothing of one that is off.

### A draw of the RHI is handed its scissor

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct RhiScissor" src="src/eQuantic.UI.Native.Engine" -->

For a backend of the app's own. `IRhiCommandList.Draw` takes an `RhiScissor` beside the uniforms: the pixels the draw
may shade, so a frame costs what it paints and not the whole surface for each command. An implementation sets it as
the pass's scissor before it draws. The rectangle always holds a pixel and lies inside the pass's target, since the
renderer draws nothing for a command that reaches none. (#2608)

```csharp
public void Draw(in DrawUniforms uniforms, in RhiScissor scissor)
{
    SetScissor(scissor.X, scissor.Y, scissor.Width, scissor.Height);   // the API's own scissor, in pixels of the target
    DrawFullscreenTriangle(in uniforms);
}
```

### `ButtonTheme` states each kind as a recipe

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="VariantStyles? Container" src="src/eQuantic.UI.Primitives" -->

`LabelWeight`, `LabelTracking`, `OutlineWidth`, `OutlineColor`, `QuietFill` and `LinkPaddingX` are gone, so code that
sets one meets CS0117. Each is a member of a part look in `Container`, and several go in one `Container`:

```csharp
// OutlineWidth = 2
Container = new() { Outline = new() { BorderWidth = 2 } }

// OutlineColor = color
Container = new() { Outline = new() { BorderColor = color } }

// QuietFill = color
Container = new()
{
    Outline = new() { Hover = new() { Background = color }, Pressed = new() { Background = color } },
    Ghost = new() { Hover = new() { Background = color }, Pressed = new() { Background = color } },
}

// LinkPaddingX = 12
Container = new() { Link = new() { Padding = EdgeInsets.Symmetric(12, 0) } }

// LabelWeight = weight, LabelTracking = tracking (the label's size is the ladder's)
Container = new() { All = new() { Type = TypeStyle.OfSize(13, weight, tracking, TypeScaling.Linear(1, 1.3f)) } }
```

An app that set none of the six writes nothing. Under `PhotonTheme`, or a theme of its own that answers no `Button`
slot, its buttons look as they did.

An app on `MaterialTheme` sees these changes on screen:

- A `Secondary` button is the filled tonal one.
- A hover, a focus and a press are a layer of the label's colour over the button. A filled or tonal button also rises
  to elevation 1 on hover.
- An `Outline` button's label is on-surface-variant and its outline is outline-variant.
- A `Ghost` button is Material's text button: a primary label and 12dp of padding at each side.
- A `Link` button gains the state layer on hover, focus and press.
- A disabled filled or tonal button has a container of on-surface at 0.1 and a label of on-surface-variant at 0.38. A
  disabled outlined or text button dims its label and draws no container, and an outlined one keeps its outline.
- A button is never narrower than 58dp, where it was 64.

See [A part's whole look](DesignSystem#a-parts-whole-look-and-a-buttons-recipes).

### `GradientSink.Add` answers the id a gradient is declared under

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public string Add(VectorPaint paint)" src="src/eQuantic.UI.Web" -->

For a realizer of the app's own. `GradientSink.Add` takes the paint and answers the id, where it took an id the caller
had made. `WebRealizer.GradientId` is no longer public: the page's sink owns the ids, so an id always names one
gradient. (#1947)

```csharp
var id = gradients.Add(paint);   // was: var id = WebRealizer.GradientId(run); gradients.Add(id, paint);
```

### A button's, a toggle's, a pressable's and a link's knobs are arguments

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool keepsPosition = false" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("Save", onPressed: Save, disabled: !valid, loading: saving)      // was: new Button("Save", onPressed: Save) { Disabled = !valid, Loading = saving }
IconButton(Icon(Icons.Heart), "Like", onPressed: Like, selected: liked)  // was: new IconButton(…) { Selected = liked }
Checkbox(any, ToggleAll, "Select all", indeterminate: some)              // was: new Checkbox(any, ToggleAll, "Select all") { Indeterminate = some }
Chip("Paid", ChipKind.Tag, variant: Variant.Success)                     // was: new Chip("Paid", ChipKind.Tag) { Variant = Variant.Success }
SegmentedControl(ranges, range, Pick, stretch: false, size: SizeVariant.Small)
// was: new SegmentedControl(ranges, range, Pick) { Stretch = false, Size = SizeVariant.Small }
Pressable(row, Open, label: "Open", canRequestFocus: false)              // was: new Pressable(row, Open) { Label = "Open", CanRequestFocus = false }
Link("/docs/Storage", title, keepsPosition: true)                        // was: new Link("/docs/Storage", title) { KeepsPosition = true }
```

`Button`'s `Disabled`, `Expand` and `Loading`, `IconButton`'s `Disabled` and `Selected`, `Checkbox`'s
`Disabled`, `Label`, `Error` and `Indeterminate`, `Chip.Variant`, `SegmentedControl`'s `Stretch`, `Size` and `Disabled`,
`Pressable`'s eight knobs (`Label`, `Selected`, `Disabled`, `Expanded`, `Role`, `CanRequestFocus`,
`Mixed` and `TreePlace`) and `Link`'s four (`Label`, `Current`, `OpensBeside` and `KeepsPosition`) are read-only. Each
constructor takes them as optional parameters after the ones it had, and its factory mirrors them, so a positional call
compiles unchanged. `Pressable.OnPressed` and `Link.Destination`, already constructor parameters, are read-only too.
An initializer that set one no longer compiles (CS0200): pass it by name instead. (#2143)

### A curve's raster is the realizer's alone

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct CurvePixels" src="src/eQuantic.UI.Native.Components" -->

`IconRasterCache.Get` goes. It took a size in dp and a scale, which cannot say on which pixels a curve stands. The
realizer asks for the raster of a node by itself, so an app shows a curve with `Icon`, `Vector` or `Drawing`, and an
`IIconRasterizer` of the app's own is asked as it was. (#2430)

### A pyramid is walked by a kernel

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

For code that draws with the engine itself: `Blur.Apply` takes a `BlurKernel` where it took a radius.
`Blur.Apply(image, BlurKernel.Backdrop(radius))` draws what it drew, and `BlurKernel.Gaussian(x, y)` is the deviation
`BoxStyle.Blur` names.

### A scroll view's `Offset` starts it, and `Request` moves it

`ScrollView.Offset` is where a view starts, read when it is first drawn, on every target. On Photon a view nobody had
scrolled yet also followed an `Offset` it was built with later, and on the web a view drawn at 0 followed the first one,
even after the person had scrolled it. Ask with a `Request` of a new version, which moves the view on every target:

```csharp
new ScrollView(rows) { Request = new ScrollRequest(version) { Offset = 500 } }
// was: new ScrollView(rows) { Offset = 500 }, built again over a view that stood at 0
```

A view opened past the end of what it holds stands at that end, and stays there when more content arrives. So a page that
loads its rows after it is drawn and puts the person back where they were asks with a `Request` once the rows are there.
Two views that take turns in the same place are one view to the tree, and the second stands where the first did: give
each a `Key`, and each starts at its own `Offset`. A view that turns to its other `Axis` starts again, at the `Offset` it
is built with then.

On the web a navigation starts the next page's own scroll views at their own offsets. A sidebar that every page built for
itself kept its place from one page to the next: put it in the [layout](ServerIntegration#uselayout-one-frame-around-every-page)
the app names with `UseLayout`, which stays while the pages change.

For a shell of your own, `ScrollRegion.Fallback` and the `fallback` of `ScrollClock.ScrollBy` are gone: the
view's position holds its offset from the first frame. `ScrollClock.Settle` takes the view's `LayoutNode`. (#2641)

### A headless picture of a unified window moves

An app with `WindowChrome.Unified` that takes its pictures with `--Eq:Photon:ScreenshotPath` gets them with its window's
insets (#2733). On a Mac the content of `SafeArea(…, SafeEdges.WindowControls)` starts 74 further in, and a plain `SafeArea`
starts 28 lower. On Windows the first ends 138 earlier and the second starts 32 lower. A build that compares those pictures
takes them again. A window with the system's own title bar is drawn as it was, except in an app that applies a culture as it
starts: the picture is drawn in that culture now, under either title bar.

### `FrameTick.TimeMs` is a `double`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? FrameTick.TimeMs is a double" -->

The time of a frame was a `float` of milliseconds, whose steps reach 2 ms after 4 hours and 40 minutes, so motion grew uneven in an app that stayed open. It is a `double` now, and code that keeps it in a `float` meets CS0266. Keep the time as a `double` and narrow the difference:

```csharp
private double _startedAtMs;                          // was: private float _startedAtMs;
var elapsed = (float)(tick.TimeMs - _startedAtMs);    // was: tick.TimeMs - _startedAtMs
```

`DeltaMs` stays a `float`. `LayoutContext.TimeMs` is a `double` as well, and the methods of Photon that take the time of a frame take a `double`, which a `float` still reaches. (#2674)

### `HandleKey` of a code surface takes the key Option changed

A type of the app's own that implements `ICodeSurfaceModel` takes one more argument in `HandleKey`, the key a press stands
on where Option changed the character it types, or null (#2629). One that has no chord of Option with a letter ignores it:

```csharp
public bool HandleKey(string key, KeyModifiers modifiers, KeyboardConvention convention, ITextClipboard? clipboard,
    string? unmodified = null)
// was: HandleKey(string key, KeyModifiers modifiers, KeyboardConvention convention, ITextClipboard? clipboard)
```

Code that calls `CodeEditorController.HandleKey` or `CodeKeymap.Handle` compiles as it is.

### A Server Action's JSON names a member as its twin does

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

A page needs no change. A client you wrote by hand that calls a Server Action reads `iD` where it read `id`, and reads and
sends a member under its own name where it used the one of a `[JsonPropertyName]`, which an action no longer knows. A member the
model has no property for is left out, where a `[JsonExtensionData]` used to collect it: send it in the dictionary, under that
member's name. JSON of your own that you write or read with `EqJson.Options` takes those names too, letter for letter:
`{"Name":"a"}` no longer sets `Name`. Give it options made for it, `EqJson.Create`, where `[JsonPropertyName]` holds and a name is
read in any case.

```csharp
// was: JsonSerializer.Serialize(product, EqJson.Options)
JsonSerializer.Serialize(product, EqJson.Create(JsonNamingPolicy.CamelCase));
```

In those, the entries of a dictionary marked `[JsonExtensionData]` are written among the members, as .NET writes them, where
they were an array that no reader could parse. (#2988, #2990)

### A program that calls an action reads the members the value was given

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Nothing changes in a page. A program of your own that calls a Server Action or reads a topic's stream over HTTP no longer
finds the computed members of the app's records in the JSON. Answer it from an endpoint of its own with `app.MapGet`, which
writes every public property. (#2357)

### Uploads are kept in a new folder when the app names none

An app without `Eq:Uploads:Folder` starts with an empty folder after the upgrade, so a file that was half sent, or that no
Server Action had received yet, is sent again. Nothing reads the old folder any more or removes what expired in it: delete
`equantic-uploads` in the system's temporary folder (#3009).

A folder you name is created closed to other accounts. If another account has to read it, create it with its permissions
before the app starts.

### A table's flexible column is 64 dp wide at least

`DataColumn.MinWidth` is now the least width of a flexible column too, and it is 64 dp unless you say so. A table whose
fixed columns took the whole room squeezed that column to nothing, and now scrolls sideways instead. Give the column the
least width its text reads well at, or let it shrink as it did:

```csharp
new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200)   // the table scrolls where 200 dp do not fit
new DataColumn("Note", GridTrack.Flex(), MinWidth: 0)         // shrinks to nothing, as before
```

A `ScrollView` you put around a table to scroll it sideways is no longer needed. Leaving it changes nothing a person
sees. (#2722)

### An insert or a delete of a sheet answers whether it did anything

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` and `SheetController.Delete` answer a `bool`, and a call that ignores it compiles as it did. An
insert that would push a cell off the sheet's last row or column used to write it over another cell, and changes nothing
now, so an app that inserts for a person reads the answer:

```csharp
if (!sheet.Insert(SheetAxis.Rows, at: 0)) ShowNotice(); // was: sheet.Insert(SheetAxis.Rows, at: 0);
```

**What an app sees change with no error:** a copy of an empty cell puts an empty line on the clipboard, where it put
nothing, and a cut in a sheet with no calculator is spent by its first paste, as it was in one with a calculator
([the sheet's commands](ListsAndData#inserting-deleting-and-copying-at-excels-size)). (#2268, #2269)

### A commit character waits for a word that is short for its entry

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_moved || item.Preselect" src="src/eQuantic.UI.Code" -->

A provider of the app's own whose entries carry `CommitCharacters` sees one of them typed alone where it used to accept
whatever the list selected: with no word typed, after one character alone, and after a word that does not begin the entry
or its parts ([what a commit character accepts](CodeEditor#what-a-commit-character-accepts)). A word typed whole also ranks
above every longer entry, for `CodeFuzzyMatch` everywhere. Nothing fails to compile (#2933).

Enter does the same in a list a space opened (`' '` in `TriggerCharacters`): it ends the line while no letter of the word is
typed. Tab accepts the first entry as before.

Mark the entry to be taken there `Preselect = true`. An entry a key or the pointer moved to is accepted too.

### A signature provider's characters carry its name

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SignatureTriggerCharacters" src="src/eQuantic.UI.Code" -->

`ICodeSignatureProvider.TriggerCharacters` and `RetriggerCharacters` are `SignatureTriggerCharacters` and
`SignatureRetriggerCharacters`. A completion provider has a `TriggerCharacters` too, so a class that answered both gave one
list to the two: with `['.']` its signatures no longer opened on `(`, and in a page the way to tell them apart did not build.

```csharp
// Before
public IReadOnlyList<char> TriggerCharacters => ['(', '['];
public IReadOnlyList<char> RetriggerCharacters => [',', ')'];

// After
public IReadOnlyList<char> SignatureTriggerCharacters => ['(', '['];
public IReadOnlyList<char> SignatureRetriggerCharacters => [',', ')'];
```

A class that implements both and declares only `TriggerCharacters` still compiles. Its signatures now open on `(`, the
contract's own, so give them their characters if they need others. (#3016)

### An app's options follow one rule

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

Three settings had two ways to be said, and turning something off had five. Each has one now, and the compiler names every
line to change, with CS1061 or CS0117 (#2367):

| was | write |
| --- | --- |
| `options.WithSsr(false)`, `options.EnableSsr = false` | `options.ServerRendering = false` |
| `[Page("/x", DisableSsr = true)]` | `[Page("/x", ServerRendering = false)]` |
| `options.WithoutPoweredByHeader()`, `options.DisablePoweredByHeader = true` | `options.PoweredByHeader = false` |
| `options.UseLinkedShellStylesheet()` | `options.LinkedShellStylesheet = true` |
| `options.UseThemeCookie("acme-theme", 30)` | `options.ConfigureThemeCookie(cookie => { cookie.Name = "acme-theme"; cookie.Days = 30; })` |
| `options.WithoutThemeCookie()` | `options.ConfigureThemeCookie(cookie => cookie.Enabled = false)` |
| `options.WithAssetProvider<T>()` | `options.AddAssetProvider<T>()` |
| `options.AllowedDeserializationAssemblies.Add(assembly)` | `options.AllowServerActionTypesFrom(assembly)` |
| `options.HtmlShell.…` | `options.ConfigureHtmlShell(shell => shell.…)` |
| `options.ContentSecurity.…` | `options.ConfigureContentSecurityPolicy(csp => csp.…)` |
| `shell.SetTitle("Acme")`, `shell.SetHtmlClass("dark")` | `shell.Title = "Acme"`, `shell.HtmlClass = "dark"` |
| `shell.AddDescription("…")` | `shell.ConfigureMetadata(seo => seo.Description("…"))` |
| `shell.AddScript(new Uri("https://…"))`, `AddStylesheet`, `AddPreconnect` | the same, with the address: `shell.AddScript("https://…")`, or a file of the app's from its root, `"/js/app.js"` |
| `gtm.WithoutConsent()` | `gtm.RequireConsent = false` |
| `gtm.WithConsentGrants(grants)` | `gtm.ConsentGrants = grants` |
| `gtm.WithDataLayerName("eqData")` | `gtm.DataLayerName = "eqData"` |
| `gtm.WithoutSpaPageViews()` | `gtm.TrackSpaPageViews = false` |
| `gtm.WithEnvironment(auth, preview)` | `gtm.EnvironmentAuth = auth; gtm.EnvironmentPreview = preview;` |

A property does not chain, so a shell written as one chain opens a block:

```csharp
.ConfigureHtmlShell(shell =>
{
    shell.Title = "Acme";
    shell.ConfigureMetadata(seo => seo.Description("What the app is"));
    shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
})
```

The lambda handed to `ConfigureHtmlShell` runs once the app's services exist, where it ran inside `AddUI`. A line after
`AddUI` that read what the lambda had set reads it too early now.

### The image cache leaves the project's folder

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

The optimized copies were kept in `obj/eQuantic/image-cache`, a folder a published app does not have. With no
`CacheDirectory` they go to a folder of the app's own under the system's temporary folder, which the server names in its
log, so the first request of each size is optimized once more after the upgrade. An app whose machine empties that folder
between deployments names one of its own, in code or in `Eq:Images:CacheDirectory`. `ImageOptimizationOptions.Validate()`
and `AllowedWidths` are gone: the options are checked as the app starts. (#2367)

### The server's own types are its own

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="internal class ServerRenderingService" src="src/eQuantic.UI.Server" -->

`HtmlTemplateEngine`, `TemplateContext`, `HotReloadService`, `ServerRenderingService` with its interface and its result, the
capabilities a render hands a page (`SsrConsent`, `SsrThemeController`, `SsrCultureController`, `SsrUiDispatcher`), the
class `ServerActionRegistry`, `ThemeCookie`, `CultureRouteMap` and its constraint, the metadata's tags (`MetaTag`,
`NameMetaTag`, `PropertyMetaTag`, `LinkTag`) and the assets' (`ScriptAsset`, `InlineScriptAsset`, `StylesheetAsset`,
`InlineStyleAsset`) are internal, and code that names one meets CS0122. Nothing an app writes needed them: it takes the
capability's interface, a page states its metadata on `SeoBuilder`, a component states its scripts and styles on
`AssetBuilder`, and `IServerActionRegistry` is still the registry an app replaces. `Set` is no longer offered on every `Dictionary<string, string>` of a file that imports
`eQuantic.UI.Server`: write `headers["x"] = "y"`. (#2374)

### A file whose name a catalog cannot hold has no member

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class WrittenPath" src="src/eQuantic.UI.Native.Build" -->

A file under `Assets`, or a font the app ships, whose name holds a control character, a line or paragraph separator
(U+2028, U+2029) or, on macOS and Linux, a backslash has no member in `Vectors` or `Fonts`. The build names the file
on one line. Rename the file, and its member is back under the new name (#3036).

---

### `ServerActionDescriptor.ParameterTypes` is gone

An app that registers a Server Action itself, through `IServerActionRegistry.RegisterAction`, drops the line that set it. The
endpoint reads the parameters off `Method`, with their defaults and their cancellation token, and code that read the types
does too (#3013):

```csharp
var types = descriptor.Method.GetParameters().Select(parameter => parameter.ParameterType);   // was: descriptor.ParameterTypes
```

## To 0.3.0-preview.2

**What got simpler.**
- **The person's settings reach every frame:** a Photon app follows its system's text size, less motion and contrast on iOS, Android and Windows, and a component reads `context.ReducedMotion` where it reads the density, on the web and on Photon ([the person's settings](DesignSystem#the-persons-settings-mode-contrast-less-motion-and-text-size)). An app built with the SDK writes nothing for it. (#499)
- **A Mac app follows while it runs:** the macOS window takes a change of light or dark, Increase Contrast or Reduce Motion the moment the person makes it, with no restart. An app built with the SDK writes nothing for it. (#1382)
- **A section in its own type:** a `Theme` wrapped around part of a screen whose `TextFamily` or `MonoFamily` differ from the app's sets the faces of every text under it, its code and the components built inside it included, on the web, on Photon and in an email; a family that ships files is declared by the page that uses it ([A section with its own faces](WriteOnceComponents#a-section-with-its-own-faces)). Nothing changes where a section names the app's own faces. (#2300)
- **A button's, a field's or an action's icon:** a button's leading icon, an icon button's icon, a field's leading
  icon, the culture switcher's icon and a revealed action's icon are each a node, an icon of a pack or a component of
  the app's own ([Interaction and Accessibility](Interaction#a-buttons-a-fields-or-an-actions-icon-is-the-apps-own-node)).
- **A formula is written with help:** each reference of a formula takes a tone, in the text and as an outline on the
  grid, an arrow or a click points a reference into the formula, F4 cycles its anchors, and the functions a calculator
  knows complete as they are typed, with the hint of the argument being written, in the cell and in the formula bar,
  on the web and on Photon ([Formulas](Formulas#editing-a-formula)). A sheet with `new FormulaCalculator()` writes
  nothing for it. (#2210)
- **A header pins or collapses over its scroll view:** `SliverAppBar` collapses into a toolbar that stays at the top, `SliverPersistentHeader` pins or collapses, and a `SliverMainAxisGroup` lets its section header go at the section's end, on the web and on Photon alike, with the look of a collapse declared as `BoxStyle.Collapsed` and nothing rebuilt ([Lists and Data](ListsAndData#sliverpersistentheader-slivermainaxisgroup-and-sliverappbar-headers-that-pin-and-collapse), [Styling](Styling#a-box-that-follows-its-headers-collapse)).
- **Focus:** a component holds the keyboard focus as a `FocusNode`, wraps any child in `Focus` and calls `RequestFocus()`, `Unfocus()`, `NextFocus()` or `PreviousFocus()` from a handler, and a `FocusScope` decides with Flutter's `TraversalEdgeBehavior` where Tab goes at its edge, on the web and on Photon alike ([Focus: a component holds the keyboard](Interaction#focus-a-component-holds-the-keyboard)). (#1897)
- **A panel, an overlay or a banner is one factory call:** `Anchored(anchor, panel, open: isOpen, onDismiss: Close)`,
  `Overlay(sheet, modal: false)` and `Banner(Variant.Warning, title, primaryAction: retry)`, where a screen wrote an
  initializer.
- **A text, an image or a status component is one factory call:** `Text(content, italic: true)`,
  `Image(src, w, h, focalPoint: new Point(0.3f, 0.7f))` and `Badge(dot: true)`, where a screen wrote an initializer.
- **A text field is one call:** `TextEntry(name, Rename, label: "Name", autofocus: true, selectOnFocus: true)`, and `TextInput`, `NumberInput` and `MoneyInput` take `disabled:` the same way ([Fields and Styles](FieldsAndStyles#a-text-field-takes-every-knob-as-an-argument)).
- **A value that animates:** `AnimatedBuilder(value, shown => …)` hands its builder a number on its way to `value`,
  over the motion it is given, and draws what the builder returns at each frame, a ring's sweep or a counter's
  digits, on the web and on Photon, with no controller to create or dispose
  ([A value that animates](WriteOnceComponents#a-value-that-animates-animatedbuilder)). (#1559)
- **A loop that pulses, fades or runs in turn:** `LoopMotion` scales and fades as well as slides, on a curve, back and
  forth and a phase ahead of its siblings, so a live dot's pulse and a typing indicator are a few nodes with no
  controller, the same on the web and on Photon
  ([Bringing a child to life in a loop](WriteOnceComponents#bringing-a-child-to-life-in-a-loop-loopmotion)). (#713)
- **An opt-in package needs no version:** `<PackageReference Include="eQuantic.UI.Lucide" />` restores at the SDK's own
  version, and every name an app sets reads `Eq…`, one root in `appsettings` (`Eq:ServerActions`, `Eq:Photon`)
  ([Package Architecture](PackageArchitecture#the-sdk-pins-its-siblings-to-its-own-version)).
- **A draggable, an adjustable, a stepper or a picker is one call:** `Draggable(sheet, axis: DragAxis.Horizontal, min: -96)`,
  `Stepper(count, Set, min: 1, max: 9)` and `DatePicker(day, Pick, disabled: true)`, where a screen wrote an
  initializer. (#2144, #2149)
- **A grid builds only the rows in view:** `SliverGrid(count, gridDelegate, itemBuilder)` lays tiles of one size in a `CustomScrollView` beside other slivers, with Flutter's two delegates, a fixed count of columns and a maximum width of a tile, and builds only the rows in view and in the cache around them, on the web and on Photon ([Lists and Data](ListsAndData#slivergrid-a-grid-that-builds-only-the-rows-in-view)). (#2066)
- **A node keyed without `new`:** every factory takes the node's `key` as its last tail, the SDK's and the ones
  generated for your components, and a list keyed by what it shows keeps each item's element, its focus and its state
  when a rebuild reorders it, on the web and on Photon ([Every factory takes a key](DeclarativeSurface#every-factory-takes-a-key)). (#2500)
- **The server needs one call:** `app.MapUI()` answers the Server Actions too, wherever the app put its own middleware, and `AddUI` may be called by a library as well as by the app, one configuration for both ([The Server Actions endpoint](ServerIntegration#the-server-actions-endpoint), [AddUI may be called more than once](ServerIntegration#addui-may-be-called-more-than-once)).
- **A theme carries records of its own:** a design language or an app declares a record, answers it from `IAppTheme.Values` and a component reads it with `context.Theme.Value<T>()`, on the web and on Photon alike, a subtree overrides it with `With(values:)`, and `eQuantic.UI.Material` publishes the roles it derives as `MaterialColorRoles` ([A theme's own records](DesignSystem#a-themes-own-records)). (#2464)
- **A centred line keeps its start in reach:** a `Row` or a `Column` with `MainAlign.Center` or `MainAlign.End` whose
  children are longer than it starts them at its start on the web too, as on Photon, so a scroller around it reaches all
  of them. What fits stands where it stood, and a wrapper written to work around it can go. (#2596)
- **A regular expression answers as .NET's:** `Regex`, its matches, groups, replacements and `Split` cross to the
  browser, where a pattern used to be refused by the build or, in `Regex.IsMatch(text, pattern)`, read as JavaScript
  reads one: `\w` takes `é` and `$` stops at a line feed alone on every target. A pattern the browser cannot match as
  .NET does throws `NotSupportedException` when it is built
  ([Supported Features](SupportedFeatures#other-utilities)). (#1131)
- **A list-detail's titles take your own content:** `ListDetail(list, detail, listTitle: () => "Inbox")` takes its titles as builders, like its panes, so a glyph beside the words or a count is a title too ([ListDetail's titles](Components#listdetails-titles-take-your-own-content)). (#2086)
- **The focus moves by direction:** `FocusInDirection(TraversalDirection.Down)` moves the keyboard to the nearest stop below the one that has it, decided from where each stop is drawn, and Up right after it takes the same path back, on the web and on Photon alike; a `FocusScope`'s `directionalTraversalEdgeBehavior` says what such a move does at its edge ([Moving by direction](Interaction#moving-by-direction)). (#1898)

### A container's `children` passed by position reaches `key`

Every factory now takes `key` before a container's trailing `children`, so a call that passed `children` by position,
after every other argument, hands the collection to `key`, which the compiler refuses (CS1503, a collection is no
`string`). Name it, as every documented call does:

```csharp
Column(Space.S3, MainAlign.Start, CrossAlign.Stretch, false, null, null, default, default, children: [ … ])
// was: Column(Space.S3, MainAlign.Start, CrossAlign.Stretch, false, null, null, default, default, [ … ])
```

A factory generated for an app's own component takes `key` the same way, before a trailing `children` that has a
default. A component whose constructor takes a parameter named `key` keeps it as the one its factory mirrors. (#2500)

### A factory handed over by its name is written as a lambda

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

A factory with only required parameters could be handed over by its name, as in `Select(Mermaid)`. It now has an
optional `key`, and C# makes no delegate out of a method whose optional parameters the delegate leaves out: CS0411, or
CS0123 where the delegate's type is written. Call it in a lambda. This holds for the SDK's factories and for the ones
generated for an app's own components:

```csharp
Column(children: [.. sources.Select(source => Mermaid(source))])
// was: Column(children: [.. sources.Select(Mermaid)])
```

A component passed this way keeps its place in the list, not its item: hand it a `key` while you are there. (#2500)

### A host built by hand states the person's settings

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

An app built with the SDK changes nothing: its shell builds the host. Code that builds a `PhotonHost` itself (a tool, a test, a design host) states all four settings its frame draws at, in one record with every member `required`, and meets CS7036 or CS1503 where it did not.

```csharp
new PhotonHost(root, theme, new SystemSettings { Mode = ThemeMode.Light, Contrast = ContrastLevel.Standard, ReducedMotion = false, TypeScale = 1 }, width, height)
// was new PhotonHost(root, theme, ThemeMode.Light, width, height)

host.Settings = host.Settings with { Mode = mode };   // was host.Mode = mode;
```

- `PhotonHost.Settings` replaces `Mode`, `Contrast` and `ReducedMotion`, and the constructor's `typeScale` goes: it is the record's `TypeScale`. Assigning an equal record asks for nothing; another asks for a frame, and builds again only the components that read what changed.
- `PhotonRealizer.Realize` takes one `SystemSettings settings` where it took `mode`, `contrast`, `typeScale` and `reducedMotion`.
- `MarkupHost`'s constructor gains `reducedMotion`, and `ComponentContext`'s constructor a last `reducedMotion`, both false when omitted.
- On Windows, `PhotonWindow.Run` takes a `ThemeMode?` where it took a `ThemeMode` and `followSystemTheme`: null follows the system's mode, a mode fixes it.
- `LayoutContext` takes less motion in its constructor (`reducedMotion`), and its init-only `ReducedMotion` goes: a value set by an initializer arrived after the frame's `ComponentContext` was made. Write `new LayoutContext(…, reducedMotion: true)` where you wrote `new LayoutContext(…) { ReducedMotion = true }`.
- On Windows, `WindowsTheme.SystemMode()` and `WindowsTheme.IsColorSetChange(nint)` go: the shell's one read of the system is now its settings record, which a window built by hand takes from `PhotonWindow.Run`'s null mode. `WindowsTheme` keeps the title bar.

```csharp
window.Run(root, theme, null)             // was window.Run(root, theme, mode, followSystemTheme: true)
window.Run(root, theme, ThemeMode.Dark)   // unchanged
```

`PhotonTester` and `ComponentTester` gain `reducedMotion` (and `PhotonTester` `contrast`), so a test states the setting a component under test reads ([Testing](Testing)).

### A Photon window on a Mac says whether it follows the system's mode

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ThemeMode? mode, int maxFrames = 0" src="src/eQuantic.UI.Native.Shell.MacOS" -->

An app built with the SDK changes nothing: its runner calls the window. On macOS, `PhotonWindow.Run` takes a `ThemeMode?` with no default where it took `ThemeMode mode = ThemeMode.Light`: null follows the system's light or dark while the window is open, a mode fixes it. Code that runs a window itself and passed no mode meets CS7036.

```csharp
window.Run(root, theme, ThemeMode.Light)   // was window.Run(root, theme): the window stays light
window.Run(root, theme, mode: null)        // follows the system's light or dark
window.Run(root, theme, ThemeMode.Dark)    // unchanged
```

Increase Contrast and Reduce Motion are followed whatever the mode. (#1382)

### `RenderChannels` takes the theme the page renders with

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Web.RenderChannels.Theme.get" src="src/eQuantic.UI.Web" -->

Code that builds a `RenderChannels` itself (a test that renders a component, a host of its own) meets CS7036:
the theme the page renders with is now its first argument, so a bridge drawn in a theme of its own can tell
whether its faces differ from the page's.

```csharp
new RenderChannels(theme, density: Density.Compact)   // was new RenderChannels(density: Density.Compact)
```

`ComponentTester` and the server pass their theme already; an app that only serves pages changes nothing.

### `EffectiveTypeStyle.Resolve` takes the faces in effect

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="static eQuantic.UI.Primitives.EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

A reader of the tree that resolves a text's look itself (a realizer, a test) meets CS1501 where it calls
`Resolve`: the merge of a role, a node and a theme now takes the theme whose FACES are in effect apart from the
theme that cuts the role.

```csharp
text.Resolve(theme, faces, content)   // was text.Resolve(theme, content)
entry.Resolve(theme, faces)           // was entry.Resolve(theme)
```

Pass the app's theme as `faces` where no section stands above the text, and the nearest `Theme` above it where one
does. A tree that only builds nodes changes nothing.

### A button's, a field's and a revealed action's icon take the developer's node

```csharp
Button("New", onPressed: Create, leading: Icon(Icons.Plus))                      // was Button("New", onPressed: Create) { Leading = Icons.Plus }
IconButton(Icon(Icons.Heart), "Like", selectedIcon: Icon(Icons.HeartFilled))     // was IconButton(Icon(Icons.Heart), "Like") { SelectedGlyph = Icon(Icons.HeartFilled) }
TextInput(value, onChanged, "Email", leading: Icon(Icons.Mail))                  // was leading: Icons.Mail
new FormInput(form, "email", leading: Icon(Icons.Mail))                          // was leading: Icons.Mail
CultureSwitcher(languages, icon: Icon(LucideIcons.Globe))                        // was CultureSwitcher(languages) { Icon = LucideIcons.Globe }
new SwipeableRow(row, "Archive", Icon(Icons.Check))                              // was new SwipeableRow(row, "Archive", Icons.Check)
iconButton.Icon            // was iconButton.Glyph
iconButton.SelectedIcon    // was iconButton.SelectedGlyph
```

A glyph does not convert to a node, so a call that handed one writes `Icon(...)` around it, as Flutter asks for
`Icon(...)` in each of these slots. A button's `Leading`, a culture switcher's `Icon` and an icon button's
`SelectedGlyph` were `init` members and move into the constructor, so an object initializer that set one meets CS0200
and passes it by name instead. An icon button's `glyph:` is `icon:`, and code that read `Glyph` or `SelectedGlyph`
reads `Icon` or `SelectedIcon`, a node. `IconButton(Icon(Icons.Close), "Close")` compiles unchanged.

The node is drawn whole, in a box that states the size and the colour the glyph took: an `Icon` that names neither
looks as it did, and one that names its own keeps it, where an icon button used to throw its node's size and colour
away. On the web that box carries the icon's colour, so the icon's `svg` carries no colour class of its own.

### A calculator's own entry assist reads the entry's positions

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Sheet.ISheetEntryAssist.CallStart" src="src/eQuantic.UI.Sheet" -->

An app that passes `new FormulaCalculator()` changes nothing. An `ISheetCalculator` of the app's own whose `Assist`
answers an `ISheetEntryAssist` of its own meets CS0535: `Language` goes, since nothing read it, `References` no longer
takes the cell, the caret and the selection are the entry's `CodePosition` and `CodeRange`, and `CallStart`, where the
hint stands, is new.

```csharp
IReadOnlyList<SheetReferenceMark> References(string text)                         // was References(string text, CellRef cell)
CodeRange? ReferenceSlot(string text, CodePosition caret)                           // was ReferenceSlot(string text, int offset)
CodePosition? CallStart(string text, CodePosition caret)                            // new
(string Text, CodeRange Selection) CycleAnchor(string text, CodeRange selection)    // was (string Text, int Caret) CycleAnchor(string text, int offset)
```

### A Photon sheet region says where its list and its hint are drawn

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SheetRegion.Notes" src="src/eQuantic.UI.Native.Components" -->

```csharp
var (bounds, surface, element, visible) = region;                    // no longer compiles
var (bounds, surface, element, visible, offered, notes) = region;
```

For a test that reads what `PhotonRealizer.Realize` hands back. `SheetRegion` gains `Offered`, the box of the
completion list, and `Notes`, the boxes of the hint, at the end, so a positional deconstruction names them, and
construction compiles as before.

### A sheet's and a code surface's factories take their list and their hint

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="int highlightedOption = -1, System.Collections.Generic.IReadOnlyList<eQuantic.UI.Primitives.Positioned!>? notes = null, string? key = null) -> eQuantic.UI.Primitives.SheetSurface!" src="src/eQuantic.UI.Components" -->

`SheetSurface(...)` and `CodeSurface(...)` take `options`, `optionsOrigin`, `highlightedOption` and `notes` at the end, the
knobs an initializer used to set. A call compiles as before; code compiled against the old factories is built again.

```csharp
SheetSurface(grid, sheet, options: list, optionsOrigin: at, highlightedOption: 0)   // was new SheetSurface(grid, sheet) { Options = list, … }
```

### `AppBar.Scrolled` is gone

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

An `AppBar` no longer takes `Scrolled`, and nothing is kept beside it. The bar's box declares its scrolled look itself, from the theme's navigation slot, as `BoxStyle.Scrolled` ([Styling](Styling#what-is-inside-a-header-that-scrolls)), so a bar inside any header follows that header's scroll. An initializer that set it no longer compiles (CS0117):

```csharp
Pinned(AppBar(Text("Inbox")))                       // was new AppBar(Text("Inbox")) { Scrolled = scrolled }
new SliverAppBar(title: Text("Inbox"), pinned: true)  // a bar that collapses, in a CustomScrollView
```

**Migration:** delete `Scrolled = …` from the `AppBar`. Put the bar in a `Pinned` for it to follow the scroll, or write a `SliverAppBar`. A bar in no header never shows its scrolled look. (#1558)

### The sliver protocol takes a `SliverContext`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SliverContext" src="src/eQuantic.UI.Components" -->

`Sliver.Layout` and `Sliver.Build` take the view's `SliverContext` beside the constraints, and the constraints and the geometry widen. A sliver an app wrote meets compile errors where it overrides them (CS0534, CS0115), and where it builds the constraints (CS7036):

```csharp
public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context)   // was Layout(SliverConstraints constraints)
public override VisualNode Build(SliverConstraints constraints, SliverContext context)        // was Build(SliverConstraints constraints)
inner.Layout(constraints, context)                    // a sliver that holds another passes the context down
new SliverConstraints(offset, overlap, paint, remainingCache, viewport, cacheExtent)   // was without overlap, the second argument
```

`SliverContext` carries the theme the view builds in (`context.Theme`). `SliverConstraints` gained `Overlap`, the second parameter, and `SliverGeometry` gained `MaxScrollObstructionExtent` and `Inner`, which default, so `new SliverGeometry(extent, paint, first, last)` still compiles. A `Deconstruct` of either lists the new members. **Migration:** add the parameter to both overrides and pass it on to every sliver the sliver holds; a sliver that pins a header of its own pins it at `constraints.Overlap`. (#1558)

### `Navigable.FocusVersion` is gone

```csharp
private readonly FocusNode _focus = new();
// in Build:   Focus(focusNode: _focus, child: navigable)   // was new Navigable(...) { FocusVersion = _version }
// in a handler: _focus.RequestFocus();                     // was _version++
```

A composite took the keyboard back by a version it bumped. It now does it through a `FocusNode` the component holds:
wrap the `Navigable` in `Focus` with that node, and call `RequestFocus()` where the version was bumped. The request is
applied after the write that follows it, as the version was, so a field the same change removes is gone first.
`TreeView` does this itself, so an app that only uses it writes nothing.

### `Focus` and `FocusScope` are in scope in every file

`UI.Focus(child, …)` and `UI.FocusScope(child, …)` join the factories every file has in scope, so an app that
declares its own `Focus` or `FocusScope` component meets an ambiguity (CS0121) where it calls one after upgrading:
rename the app's component, or call it as `MyApp.Focus(...)`. `IVisualNodeVisitor` gains a member for each new node;
an app that implements the visitor adds them. (#1897)

### An anchored panel's, an overlay's and a banner's knobs are arguments

```csharp
Anchored(anchor, panel, open: isOpen, onDismiss: Close, placement: AnchorPlacement.BottomEnd)
// was: new Anchored(anchor, panel) { Open = isOpen, OnDismiss = Close, Placement = AnchorPlacement.BottomEnd }
Overlay(sheet, modal: false, label: "Filters")                     // was: new Overlay(sheet) { Modal = false, Label = "Filters" }
Popover(trigger, content, open, placement: AnchorPlacement.TopCenter)    // was: new Popover(…) { Placement = … }
Tooltip(child, message, placement: AnchorPlacement.BottomCenter)         // was: new Tooltip(…) { Placement = … }
Banner(Variant.Warning, title, primaryAction: retry, onDismiss: Hide)    // was: new Banner(…) { PrimaryAction = retry, OnDismiss = Hide }
Drawer(content, open, edge: DrawerEdge.End, width: 280)                  // was: new Drawer(…) { Edge = DrawerEdge.End, Width = 280 }
```

`Anchored`'s twelve knobs (`Placement`, `At`, `Gap`, `Open`, `OnDismiss`, `MatchAnchorWidth`, `OpenOnHover`,
`PanelRole`, `ActiveIndex`, `DescribesAnchor`, `ScrimStyle` and `Motion`), `Overlay`'s five (`Modal`, `Label`, `Alert`,
`Open` and `Motion`), `Popover.Placement`, `Tooltip.Placement`, `Banner`'s `PrimaryAction`, `SecondaryAction` and
`OnDismiss`, and `Drawer`'s `Edge` and `Width` are read-only. Each constructor takes them as optional parameters after
the ones it had, and its factory mirrors them, so a positional call compiles unchanged. An initializer that set one no
longer compiles (CS0200): pass it by name instead. (#2140, #2141)

### A text's, an image's and the status components' knobs are arguments

```csharp
Text("Draft", italic: true, transition: fade)                  // was: new Text("Draft") { Italic = true, Transition = fade }
Text("", TypeRole.BodyM, spans: [new TextRun("Read "), link])  // was: new Text("", TypeRole.BodyM) { Spans = [...] }
Image(src, 220, 220, focalPoint: new Point(0.3f, 0.7f), zoom: 1.5f)  // was: new Image(src, 220, 220) { FocalPoint = …, Zoom = … }
Avatar("AB", name: "Ana", status: PresenceStatus.Online)       // was: new Avatar("AB", name: "Ana") { Status = … }
Badge(dot: true)                                               // was: new Badge { Dot = true }
EmptyState(icon, title, action: retry, secondaryAction: back)  // was: new EmptyState(icon, title) { Action = retry, … }
Markdown(source, style: theme)                                 // was: new Markdown(source) { Style = theme }
PageIndicator(5, page, variant: Variant.Secondary)             // was: new PageIndicator(5, page) { Variant = … }
```

`Text`'s `Italic`, `ExcludeFromSemantics`, `Spans`, `Gradient` and `Transition`, `Image`'s `DarkSource`,
`CornerRadius`, `FocalPoint` and `Zoom`, `Avatar`'s `ImageSource` and `Status`, `Badge`'s `Neutral`, `Dot` and `Ring`,
`EmptyState`'s `Action` and `SecondaryAction`, `Markdown.Style` and `PageIndicator.Variant` are read-only. Each
constructor takes them as optional parameters after the ones it had, and its factory mirrors them, so a positional
call compiles unchanged. An initializer that set one no longer compiles (CS0200): pass it by name instead. An image
checks its focal point and its zoom when it is built, and the `ArgumentOutOfRangeException` names `focalPoint` or
`zoom`, where it named the property. (#2147)

### A text field's knobs are arguments

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, selectOnFocus: true);
// was: new TextEntry(name, Rename) { Label = "Name", OnSubmit = Commit, SelectOnFocus = true }
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check);
// was: new TextInput(email, SetEmail, "Email") { Disabled = saving, OnFocusChanged = Check }
```

Every knob of `TextEntry` is read-only, and its constructor and its factory take them all: `label`, `placeholder`,
`disabled` and `obscure` where the factory already had them, then `description`, `invalid`, `onSubmit`,
`onFocusChanged`, `kind`, `formatter`, `role`, `autofocus`, `selectOnFocus` and `lines`. `TextInput` takes
`disabled`, `autofocus`, `obscure` and `onFocusChanged`, and `NumberInput` and `MoneyInput` take `disabled`, the same
way. An initializer that set one no longer compiles, with CS0200 for `TextEntry` and CS0272 for the three
components, whose setters stay private: pass it as an argument. (#2142)

### A sheet surface's model hears a press before the keyboard moves

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ISheetSurfaceModel.PressBegins" src="src/eQuantic.UI.Primitives" -->

A model of the app's own behind a `SheetSurface` (an `ISheetSurfaceModel` other than `SheetController`) meets CS0535:
`PressBegins()` is new, called by each target when a press on the grid begins, before it moves the keyboard to the
sheet. `SheetController` uses it to keep the formula bar's hint for a press that points; a model with nothing to do
there leaves it empty.

```csharp
public void PressBegins() { }   // new: a press on the grid begins
```

### `AnimatedBuilder` is in scope in every file

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

`UI.AnimatedBuilder(value, builder, …)` joins the factories every file has in scope, so an app that declares its own
`AnimatedBuilder` component meets an ambiguity (CS0121) where it calls one after upgrading: rename the app's
component, or call it as `MyApp.AnimatedBuilder(...)`. `IVisualNodeVisitor` gains a member for the new node; an app
that implements the visitor adds it. (#1559)

### A loop's endpoints are `from` and `to`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

```csharp
LoopMotion(bar, LoopEffect.SlideX, from: -0.35f, to: 1.05f, durationMs: 1200, hideAtRest: true);
// was: new LoopMotion(bar, LoopEffect.SlideX, fromX: -0.35f, toX: 1.05f, durationMs: 1200) { HideAtRest = true }
```

A loop's endpoints are in its effect's unit now, a fraction of the width, a factor or an opacity, so `fromX` and `toX`
are `from` and `to`: a call that named them meets CS1739, and code that read `FromX` or `ToX` meets CS1061. Every knob
of `LoopMotion` is read-only and its constructor takes them all, so an initializer that set `HideAtRest`, `Effect` or
`DurationMs` meets CS0200: pass `hideAtRest:` as an argument. A loop made with `repeat: AnimationRepeat.None`, or with a
`phase` outside 0 up to 1, throws when it is made. (#713)

A loop takes its child's bounds on both targets. The browser used to give it the column's
width, so a child with a width of its own slid by a fraction of the column: it slides by a fraction of itself now, and
a wider child, or an endpoint further out, brings the old distance back. A text or a row that
hugs inside an `OpacityMask` takes its column's width in the browser now, as it does alone and as Photon draws it, so
its gradient runs across that width: give the child a width of its own to keep the gradient on the words. (#713)

### A pass of the RHI is `IDisposable`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IRhiCommandList : IDisposable" src="src/eQuantic.UI.Native.Engine" -->

For a backend of the app's own. `IRhiCommandList` is `IDisposable`, and the renderer disposes every pass it begins,
so a frame that throws mid-pass leaves the device ready for the next one. An implementation adds a `Dispose` that
lets go of a pass that was never submitted, and does nothing after `Submit`.

```csharp
public void Dispose() { if (!_submitted) Abandon(); }   // a pass that threw is let go, never left open
```

### The SDK's names are `Eq…`, and an opt-in package takes the SDK's version

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EQ4011" src="src/eQuantic.UI.Sdk/Sdk" -->

Everything an app writes outside C# is renamed from `EQuantic…` to `Eq…`, and a build or a start that still uses an old
name stops, naming what to write instead: the SDK reads an old name only to refuse it, never as a setting.

- **Properties.** Rename each `EQuantic…` property of your csproj, your `Directory.Build.props`, your command line and
  your CI's environment to `Eq…` (`EQuanticSourceMaps` is `EqSourceMaps`, `EQuanticSigningIdentity` is
  `EqSigningIdentity`, `EQuanticBundleId` is `EqBundleId`, `EnableEQuanticUICompilation` is `EqEnableCompilation`),
  and the metadata `EQuanticFont="true"` on an `EmbeddedResource` to `EqFont="true"`. Delete `IsEQuanticDevMode`, which is the
  SDK's own now. `EQuanticUIVersion` has no new name: the SDK no longer reads it, and every `eQuantic.UI` package takes the
  SDK's version. A project outside the SDK that reads it (a `Directory.Build.props` that feeds a central `PackageVersion`,
  say) needs a property with a name of your own. A build that still names one fails with [EQ4011](Diagnostics), listing
  every old name with the new one. An icon pack of your own declared with `EQuanticIconPack.marker` is
  `EqIconPack.marker` now, and a reference to a pack built with the old one fails with EQ4011 naming the pack.
- **Targets.** `CompileEQuanticUI` is `EqCompile` and `CopyEQuanticRuntime` is `EqCopyRuntime`; every other
  `EQuantic…` target is `Eq…`. **Act on this one:** MSBuild accepts a hook on a target that does not exist, so
  a target of yours that is ordered `BeforeTargets` or `AfterTargets` `CompileEQuanticUI`, `CopyEQuanticRuntime` or
  `EQuanticVectors` stops running with no error. Search your projects for the old names and write `EqCompile`,
  `EqCopyRuntime` and `EqVectors`.
- **Configuration.** One root, `Eq`: move the `"EQuantic"` section of `appsettings.json` to `"Eq"`
  (`EQuantic:ServerActions` is `Eq:ServerActions`, and so `Eq:ContentSecurityPolicy`, `Eq:FrameHost`,
  `Eq:ServerEvents` and `Eq:Uploads`), and the `"Photon"` section under it as `Eq:Photon`. In the environment
  `EQuantic__X` is `Eq__X` and `Photon__X` is `Eq__Photon__X`; on a command line `--Photon:MaxFrames 120` is
  `--Eq:Photon:MaxFrames 120`. An app that still has a section the SDK read under the old root does not start: the
  server stops at its start and a Photon app before its window opens, each naming the old key and the new one. A section
  of your own under `EQuantic` or `Photon` (a `"Photon": { "AppId": … }` of a networking library, say) was never the SDK's
  and is left alone.
- **Versions.** Drop the `Version` of every `eQuantic.UI.*` reference, with or without Central Package Management:
  `<PackageReference Include="eQuantic.UI.Lucide" />` takes the SDK's version, and `Version="$(EQuanticUIVersion)"`
  keeps working until you drop it, as long as nothing sets the property: unset it is empty, and the reference has no
  version. A version of another number, in a `Version`, a `VersionOverride` or a central
  `PackageVersion`, fails with [EQ4010](Diagnostics). Beside the repository's own source tree a package is a
  project: a reference without a version fails with [EQ4012](Diagnostics), which says to write the
  `ProjectReference`.

The old names are refused through the 0.x and 1.x lines and leave in the first preview of 2.0.

### A draggable's, an adjustable's, a stepper's and a picker's knobs are arguments

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="DragAxis axis = DragAxis.Vertical" src="src/eQuantic.UI.Primitives" -->

```csharp
Draggable(sheet, Settle, axis: DragAxis.Horizontal, min: -96, max: 0)
// was: new Draggable(sheet, Settle) { Axis = DragAxis.Horizontal, Min = -96, Max = 0 }
Adjustable(handle, Resize, role: AdjustableRole.Separator, label: "Panel width")
// was: new Adjustable(handle, Resize) { Role = AdjustableRole.Separator, Label = "Panel width" }
Stepper(count, Set, min: 1, max: 9, suffix: " guests")   // was: new Stepper(count, Set) { Min = 1, Max = 9, Suffix = " guests" }
Calendar(day, Pick, label: "Check-in")                    // was: new Calendar(day, Pick) { Label = "Check-in" }
DatePicker(day, Pick, disabled: saving)                   // was: new DatePicker(day, Pick) { Disabled = saving }
```

`Draggable`'s seven knobs (`Axis`, `Min`, `Max`, `RestOffset`, `OnMoved`, `Normalized` and `Follows`), `Adjustable`'s
five (`Value`, `Role`, `ValueText`, `Axis` and `Label`), `Stepper`'s seven (`Min`, `Max`, `Step`, `Size`, `Disabled`,
`Suffix` and `Label`), `Calendar.Label`, the `Disabled` of `DatePicker`, `DateTimePicker`, `TimePicker` and `Select`,
and the `TitleHidden` of `DatePicker`, `DateTimePicker` and `Select` are read-only. Each constructor takes them as
optional parameters after the ones it had, and its factory mirrors them, so a positional call compiles unchanged.
`Draggable.OnReleased` and `Adjustable.OnAdjust`, already constructor parameters, are read-only too. An initializer
that set one no longer compiles, with CS0200 for `Draggable`, `Adjustable` and `Stepper` and CS0272 for the calendar
and the pickers, whose setters stay private: pass it by name instead. (#2144, #2149)

### `ScrollView.OnViewportChanged` reports the viewport's `Size`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ScrollView.OnViewportChanged.get -> System.Action<eQuantic.UI.Primitives.Size>?" src="src/eQuantic.UI.Primitives" -->

A scroll view reports the size of its viewport, both extents of the room inside the scroller, where it reported one number, the extent along its axis. `ScrollView.OnViewportChanged` is `Action<Size>?`, and the `Action<float>?` shape is gone, with nothing kept beside it. A handler an app wrote meets a compile error where it uses the number (CS0029 where it stores it, CS0123 where it is a method group):

```csharp
OnViewportChanged = viewport => _height = viewport.Height   // was h => _height = h
```

**Migration:** read `viewport.Height` where the handler read the number on a vertical view, and `viewport.Width` on a horizontal one. `viewport.Width` on a vertical view is the extent across the axis, which is what a `SliverGrid` counts its columns from. A `CodeBlock`'s own `OnViewportChanged` keeps its `Action<float>?`. (#2066)

### `SliverConstraints` takes `CrossAxisExtent`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` gained `CrossAxisExtent`, Flutter's `crossAxisExtent`, as its last constructor parameter, with no default, so a sliver that builds the constraints of others (a group of its own) cannot forget to pass it on. Where an app builds one it meets CS7036:

```csharp
new SliverConstraints(offset, overlap, paint, remainingCache, viewport, cacheExtent, crossAxisExtent)   // was without crossAxisExtent, the last argument
```

**Migration:** pass the extent your sliver was handed (`constraints.CrossAxisExtent`) on to the slivers it holds. The constructor in the sliver protocol's entry above takes it too, after the six arguments that entry shows. A `Deconstruct` of the constraints lists the new member last. (#2066)

### `app.UseServerActions()` is gone: `MapUI` maps the actions

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

An app that calls `UseServerActions` meets CS1061 (`UseServerActions` and the public `ServerActionsMiddleware` are removed): delete the line. `MapUI` maps `POST /api/_equantic/actions`, anonymous to ASP.NET Core's authorization middleware and decided by the SDK's own rule, and the endpoint runs after the app's whole pipeline.

```csharp
app.UseAuthentication();
app.UseAuthorization();
// app.UseServerActions();   // delete
app.MapUI();
```

What answers differently:

- **Middleware written after the old call now runs before every action.** A check on every `/api/*` request or a status code page that stood after `UseServerActions` runs ahead of an action now.
- **Under a fallback policy, an `[AllowAnonymous]` action is open.** It was answered 401 through the documented order, because ASP.NET Core's middleware challenged the shell's fallback endpoint before the actions' middleware ran. An action that names no requirement is still answered 401, by the SDK's rule.
- **A signed-in caller is read wherever the app wrote `UseAuthentication`.** An app that wrote `UseServerActions` before it had a signed-in caller of an `[Authorize]` action answered 401.
- **The log category is `eQuantic.UI.Server.ServerActionsEndpoint`.** A `Logging:LogLevel` entry for `eQuantic.UI.Server.ServerActionsMiddleware` is ignored without a word: rename it.
- **Every app now answers `POST /api/_equantic/actions`: read this.** An app that left out `UseServerActions` on purpose, or whose actions were never reachable, now exposes every `[ServerAction]` of the assemblies it scans, a library scanned only for its pages included. Put the action's own `[Authorize]` on every action that must not be open, or set a fallback policy (`SetFallbackPolicy(...RequireAuthenticatedUser())`), under which an action that names no requirement is answered 401.
- **The path is the SDK's.** An app route at `/api/_equantic/actions` is now ambiguous with it. And `MapUI` on a `RouteGroupBuilder` takes the group's prefix for the pages, while the browser still posts to the fixed path, so call `MapUI` on the application, not on a group.
- **An `IAuthorizationHandler` that succeeds when the endpoint is anonymous now passes every `[Authorize(Policy = …)]` action: check yours.** The endpoint carries `AllowAnonymous`, as the uploads' and the server events' endpoints do, and a policy is evaluated with the `HttpContext` as its resource. A handler written as a workaround for a global requirement, which succeeds for an endpoint with `IAllowAnonymous`, answers for the actions too; make it check the action's own requirement, or leave actions out.
- **A container or the image optimizer named by two `AddUI` calls says the same in both.** `UseGtm("GTM-X")` and `UseImageOptimization(...)` called by a library and by the app are kept once when the settings are equal, and refused at startup, naming the setting, when they differ: the first call's consent gate or quality never wins in silence.
- **An app's own authorization result handler stops seeing actions.** A refused action is answered with the SDK's JSON 401 or 403, which the runtime reads; pages and navigations still go through the handler.

### `SsrCacheDuration`, `MapScriptJs` and `MapPages` are gone

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

Three members that nothing read leave, and each meets a compile error where it was called.

```csharp
[Page("/pricing")]                                  // was [Page("/pricing", SsrCacheDuration = 60)]
app.MapGet("/theme.js", () => Results.Text(js, "text/javascript"));   // was app.MapScriptJs("/theme.js", () => js)
app.MapUI();                                        // was app.MapPages(); app.MapUI();
```

- `PageAttribute.SsrCacheDuration`: delete the named argument. Every page is answered `Cache-Control: no-store`, and a page's document carries a nonce and per-user state, so it was never cached.
- `ScriptEndpointExtensions` and both `MapScriptJs` overloads: write `MapGet` with the same path, which is all the method did.
- `UIExtensions.MapPages`: delete the call. `MapUI` maps every page, and an app that called both mapped each page twice.

The members removed, for a search of the build's errors: `ScriptEndpointExtensions` and both `MapScriptJs`, `UIExtensions.MapPages`, `ServerActionsMiddleware` (its constructor and `InvokeAsync`), `ServerActionRequest`, `UIExtensions.UseServerActions`, and `PageAttribute.SsrCacheDuration`.

### `With` takes the records to lay over the theme

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="System.Collections.Generic.IReadOnlyList<object!>? values = null) -> eQuantic.UI.Primitives.IAppTheme!" src="src/eQuantic.UI.Primitives" -->

`AppThemeExtensions.With` gains `IReadOnlyList<object>? values = null` as its last parameter, and the signature without it is gone. A call compiles as written, and a project built against the old one is built again.

```csharp
theme.With(values: [inks with { Paper = paper }])
```

### `ThemeBridge.SerializeJson` takes the writer of a record

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="System.Func<object!, string!>? writeRecord = null) -> string!" src="src/eQuantic.UI.Web" -->

Code that writes a theme's JSON itself passes the function that writes one record, `ThemeBridge.SerializeJson(theme, record => …)`: the server hands it the writer of a Server Action's result. A theme that carries records and is written with no function throws, naming the theme; a theme with none writes the JSON it always did, and the call needs no second argument.

### Material's light on-container roles are tone 30

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

An app on `MaterialTheme` sees four light colours change: `on-primary-container`, `on-secondary-container`, `on-tertiary-container` and `on-error-container` move from tone 10 to tone 30, as Google's current scheme states them (the baseline's `#4F378B`, `#4A4458`, `#633B48` and `#8C1D18`, where the package carried `#21005D`, `#1D192B`, `#31111D` and `#410E0B`). The SDK's Success, Warning and Info follow the same tone for their text on a container. A screenshot that holds one of these is taken again.

### A colour token the server writes carries its raised-contrast legs only when it steps up

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? EqJson writes a ColorToken as its twin holds it" -->

`EqJson` wrote every `ColorToken` with both `MoreLight` and `MoreDark`, equal to the Standard legs when the token stated none, and the browser read their presence as a token that switches at the raised contrast level, so a token a Server Action returned hydrated to a class the server never wrote. A token now crosses with those legs only when `DiffersAtMore`; code that compared the JSON of a token with the legs present compares the new shape.

### `ListDetail`'s titles are builders, in its constructor

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

```csharp
ListDetail(list, detail, back, listTitle: () => "Inbox", title: () => open?.Title)   // was ListDetail(list, detail, back) { ListTitle = "Inbox", Title = open?.Title }
```

**Migration:** `ListTitle` and `Title` are `Func<VisualNode?>?`, called once for each shape that shows the pane, and
the constructor and the factory take them after `onBack`, so a `style` passed by position is now passed by name. The
wide shape shows the detail's pane with nothing chosen too, so the detail's builder also runs then, and answers for
it: `() => open?.Title`. A builder that returns nothing draws no bar, as a null title did. (#2086)

### `PointerEvent` carries its `Delta`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Point Delta" src="src/eQuantic.UI.Primitives" -->

`PointerEvent` gained `Delta`, how far the pointer moved since its previous event, as its third constructor parameter.
An app that only listens writes nothing. Code that builds an event itself, a test's as a rule, passed `Kind` in that
place and meets CS1503 and CS7036, and a `Deconstruct` lists the new member third:

```csharp
new PointerEvent(PointerPhase.Down, at, Point.Zero, PointerKind.Mouse, buttons, modifiers, 1, Point.Zero, 0)
// was: new PointerEvent(PointerPhase.Down, at, PointerKind.Mouse, buttons, modifiers, 1, Point.Zero, 0)
```

**Migration:** pass `Point.Zero` for a down, an up, a cancel and a scroll, and the travel since the last event for a
move ([the pointer's events](Interaction#listener-the-raw-pointer-over-any-subtree)). (#1664)

### A shell's links are a `SystemLinks`, and `UrlLauncher` takes it

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="abstract class SystemLinks" src="src/eQuantic.UI.Native.Hosting" -->

An app built with the SDK writes nothing: it injects `IUrlLauncher` as before. Code of the Photon track that derived
from `UrlLauncher`, or built a `MacUrlLauncher` or a `WindowsUrlLauncher` itself, meets CS0509 or CS0246: the class is
sealed, the two are gone, and what a shell knows of its system's links is a `SystemLinks`, whose `Hand` and `Claimed`
are the two members the launcher used to ask of its subclass. Its maps read the same one.

```csharp
new UrlLauncher(policy, new MyLinks(), logger)   // was: new MyLauncher(policy, logger), a UrlLauncher
```

(#916)

---

## To 0.3.0-preview.1

**What got simpler.**
- **A sheet calculates, and an app opts in with a package and one argument:** `<PackageReference Include="eQuantic.UI.Sheet.Formulas" />` and `new SheetController(calculator: new FormulaCalculator())` give a sheet Excel's formulas, in the browser and on Photon alike ([Formulas](Formulas)). An app that does not reference the package has none of it in its bundle or its build.
- **A package of write-once C# reaches the browser:** a package that packs its sources with an `EqSourceLibrary.marker` is compiled with each app, as a project the app references is, and the served `runtime.js` does not change ([Package Architecture](PackageArchitecture#a-source-library-a-package-of-write-once-c)).
- **A page downloads the components it reaches, and nothing else:** the runtime a page loads first is a core of 179,689 bytes gzip, from 425,369 in 0.2.0-preview.80, and the document preloads the modules its page imports, so a first load fetches them in one round ([Performance](Performance#what-a-page-downloads-measured)). Nothing an app writes changes. (#2196: #2199, #2242, #2260, #2270, #2271)
- **A component hears the app shown, hidden, paused and resumed,** through `IAppLifecycle`, on the web, Windows, Android, the Mac and the iPhone ([Capabilities](Capabilities)). (#2187, #2232)
- **A reader hears where a field's caret stands and what was typed, and that a field is a password's,** on Windows and Android, and a code surface says it is invalid. (#2259, #2261, #2263, #2183)

### `ISheetCalculator` widens, and `SheetController` takes it

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

`ISheetCalculator` is new in this release, and `SheetController` takes one as an optional third argument, so
`new SheetController(rows, cols)` compiles as before. An app on 0.2.0-preview.80 meets none of the rest: only a
calculator written against `main` between the two releases, where the seam first came with the typed values of a
cell (#2206), meets compile errors where it implements the interface:

```csharp
calculator.Bind(cell, input);                       // NEW: the input the document now holds at cell, claimed or not
SheetValue v = calculator.Evaluate(cell, document); // was Evaluate(cell, input, document)
calculator.Dependents(changedCells);                // was Dependents(cell); now over a set, each answer once, in order
calculator.Circular;                                // NEW: the cells on a cycle
calculator.Store(typed);                            // NEW: how a typed entry is stored
calculator.Display(input);                          // NEW: the stored input as the culture shows it
calculator.Holder;                                  // NEW: the document that holds the calculator
new SheetController(rows: 1000, cols: 26, calculator: calc)   // was new SheetController(rows, cols)
```

`Shift`, `Relocate`, `Move` and `Assist` are declared too, for the releases that follow: references following
inserts, deletes, fills and moves, and the editing of a formula. **Migration:** a calculator binds an input when it
is written and evaluates what it bound; implement the new members, or use `FormulaCalculator`, which implements all
of them. A document holds one calculator and a calculator is held by one document: giving a second document the same
instance throws `InvalidOperationException`. Without a calculator nothing changes: `=1+1` is still the text typed. (#989, #2208)

### A cell holds the value it means, beside what was typed

A cell of a sheet is a number, a text, a boolean, a date or one of Excel's errors, read once in the app's culture
when its input is written. Its snapshot carries both, so code that read the text from `Value` meets CS0029, a
deconstruction into two meets CS8129, and a call naming `SetCell`'s parameter meets CS1739:

```csharp
SheetCellSnapshot cell = document.Snapshot(at);
string typed = cell.Input;                 // was cell.Value
SheetValue meant = cell.Value;             // NEW: the number, text, boolean, date or error it means
var (at2, input, value) = cell;            // was var (at2, value) = cell
document.SetCell(at, input: "1,000");      // the parameter was value
```

`SheetController.Fill` and `CommitFill` take whether a fill is a series and whether Ctrl swapped it, both optional.
**Migration:** read `Input` where the code wanted the text a person typed, and `Value` where it wanted what the cell
holds: a sum, a sort or a comparison. (#987, #2206)

### `SemanticNode` carries a field's caret and a password's mark

`SemanticNode`, what each target's screen reader reads, gains `Selection` (where the caret stands, or what is
selected) and `Obscured` (the field is a password's), each at the end of its constructor and its `Deconstruct`. A
call by position compiles unchanged; a deconstruction into eighteen meets CS8129:

```csharp
var (role, id, bounds, label, value, disabled, @checked, expanded, current, selected, heading,
     live, range, place, extent, tree, invalid, description, selection, obscured) = node;   // two more
```

**Migration:** add the two outputs, or read the members by name (`node.Label`). (#2259, #2261)

### A call compiles unchanged, against a rebuilt library

`UI.CodeSurface` takes `description` and `invalid` (#2183), and `SheetController`'s constructor, `Fill` and
`CommitFill` take the optional arguments above. A call compiles as before; a library compiled against
0.2.0-preview.80 that calls one of them is rebuilt against this release, or meets `MissingMethodException`.

### What answers differently

- **A grouped number of eighteen digits or more is a number** (`999,999,999,999,999,999` in en-US), and `1, Jan 2026`
  is a date there: a letter anywhere lets .NET's own reader decide. An empty write over an empty cell changes
  nothing, and a descending series of times stays a time of day. (#2214)
- **A bare type as the case of a `switch` statement tests the type**, as C# does. It was compiled to an equality with
  the class, with no diagnostic. `string.CompareOrdinal`'s five-argument overload builds. (#2222, #2223)
- **The runtime is a set of modules.** The served page loads a core and imports each component's module where it
  reaches it, from `/_equantic/runtime/<hash>/`, with a `<link rel="modulepreload">` per module of its graph. A
  static class that holds no state, `UI` included, crosses as one function per method. Nothing an app writes
  changes. (#2242, #2260, #2270, #2271)

---

## To 0.2.0-preview.80

**What got simpler.**
- **A scroll view composes lists that each build only what is visible:** `CustomScrollView` lays slivers out along one axis and `SliverList` builds only the items in view and the cache around them, finding them by arithmetic over the extents the app states. `ListView` is now one `SliverList` in a `CustomScrollView` and is used as before ([Components](Components)).
- **A dialog, a notice, a tooltip or an avatar:** what a dialog, a toast, a banner, an empty state, a tooltip, an avatar
  and the consent card show is a node, a row with an icon or a component of the app's own, and a dialog is named by its
  title whatever the title is ([Components](Interaction#a-dialog-a-notice-a-tooltip-or-an-avatar-shows-the-apps-own-content)).
- **A focus-scoped shortcut is one factory call:** `Shortcut(child, chord, onPressed, focusScoped: true, enabled: open)`, where a screen wrote `new Shortcut(…) { FocusScoped = true }` ([Components](Components)).
- **Navigation takes your own content:** an `AppBar`'s title, leading slot and actions are nodes, so a logo or a row of a glyph and a word is the title and still the screen's one heading, and a destination's icon is a node written `Icon(Icons.Mail)`, a pack's glyph or an avatar ([Components](FieldsAndStyles#navigation-takes-your-own-content)).
- **An accessor reaches the browser as C# writes it:** an interface's default event works there as it does in
  .NET, an abstract component base or a primitive component keeps its indexer, its statics and its computed
  properties, and a mark that can mean nothing on an accessor is told at build time instead of being ignored.
- **A part takes a name of its own:** `Semantics(child, label)` names a composite that draws no words, a row of
  stars or a glyph beside an avatar, as one picture ([Components](Interaction#a-part-takes-a-name-of-its-own)).
- **Photon on Windows:** Narrator reads a window through UI Automation, a window takes the files a person drops on
  it or picks, a shipped variable face is set at its weight, and a cut line ends in an ellipsis inside its width
  ([Photon](Photon)).

### A dialog, a toast, a banner, an empty state, a tooltip, an avatar and the consent card take the developer's own content

```csharp
Dialog(title, content: "It goes for good.", actions)          // was Dialog(title, body: "It goes for good.", actions)
new DialogAction(Child: "Delete", Delete)                      // was new DialogAction(Label: "Delete", Delete)
Toast(content: "Sent", action: "Undo", onAction: Undo)         // was Toast(message: "Sent", actionLabel: "Undo", onAction: Undo)
Banner(Variant.Info, "Offline", content: "Syncing later")      // was Banner(Variant.Info, "Offline", body: "Syncing later")
EmptyState(icon, "Inbox zero", content: "Nothing waits")      // was EmptyState(icon, "Inbox zero", body: "Nothing waits")
Tooltip(anchor, message: "Search")                             // was Tooltip(anchor, text: "Search")
Avatar(child: "JD", name: "Jane Doe")                          // was Avatar(initials: "JD", name: "Jane Doe")
CookieConsent("/privacy", title: "Cookies", content: "We count visits.", accept: "Allow", reject: "Refuse", policy: "Policy")
// was new CookieConsent("/privacy") { Title = "Cookies", Body = "We count visits.", AcceptLabel = "Allow",
//                                     RejectLabel = "Refuse", PolicyLabel = "Policy" }
dialog.Content    // was dialog.Body
action.Child      // was action.Label
toast.Content     // was toast.Message
toast.Action      // was toast.ActionLabel
banner.Content    // was banner.Body
emptyState.Content    // was emptyState.Body
tooltip.Message   // was tooltip.Text
avatar.Child      // was avatar.Initials
```

Each text is a node where it was a string, and a call that passes the words by position compiles unchanged, since a
string converts to a node. One that names a renamed parameter meets CS1739 and names the new one, and code that read a
renamed member reads its new name: a dialog's, a banner's and an empty state's `body` is `content` (Flutter's `AlertDialog.content` and
`MaterialBanner.content`), a dialog action's `Label` is `Child`, a toast's `message` is `content` and its `actionLabel`
is `action` (`SnackBar.content`), a tooltip's `text` is `message` (`Tooltip.message`), and an avatar's `initials` is
`child` (`CircleAvatar.child`). The consent card's five texts move from `init` members into the constructor, and left
null each is still the SDK's localized default.

An avatar draws its `child` whole, never the first two characters, so pass the initials to draw. `Avatar("")`, a
person with no initials, still draws the person glyph, as `Avatar()` does. It keeps its tint when it has a `name` or a string `child`; one whose `child` is any other node takes the
palette's first tint, so an app that wants distinct tints passes `name:` (`name` is the tint's seed, and the photo's
accessible name). An `Icon` handed to an empty state, whose `icon` is now any node, keeps its own size and colour
when it names them, and is drawn at the well's when it names none.

A dialog is named by its title through a `LabelPart` that names only the dialog, so its element carries
`aria-labelledby` where it carried `aria-label`; a toast's action is named by its words and no longer carries an
`aria-label` of its own; and a tooltip's description follows the words of its drawn panel, so a tooltip of plain text
keeps the id it had.

### A shortcut's `FocusScoped` and `Enabled` are arguments

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true, enabled: canSave);
// was: new Shortcut(form, KeyChord.Command("s"), Save) { FocusScoped = true, Enabled = canSave }
```

`Shortcut.FocusScoped` and `Shortcut.Enabled` are read-only: the constructor takes them as `focusScoped:` and
`enabled:`, and so does the `Shortcut` factory. An initializer that set either no longer compiles (CS0200). (#2074)

### `AppBar` and `NavItem` take nodes

`AppBar`, `NavItem` and `MergeSemantics` change shape, and nothing is kept beside the old one ([Components](FieldsAndStyles#navigation-takes-your-own-content)).

```csharp
AppBar(Text("Inbox"), actions: [search, filter, sort, more])   // was new AppBar("Inbox") { Actions = [search, filter, sort] }
new NavItem(Icon(Icons.Mail), "Inbox")                          // was new NavItem(Icons.Mail, "Inbox")
MergeSemantics(row, headingLevel: 1)                            // one heading, level 1 to 6
NavigationRail(items, page, Go, leading: logo)                  // was new NavigationRail(items, page, Go) { Leading = logo }
```

- **`AppBar` takes nodes.** Its constructor is `AppBar(VisualNode title, VisualNode? leading = null, IReadOnlyList<VisualNode>? actions = null, NavigationTheme? style = null)`, and `Leading` and `Actions` are no longer `init` properties, so `new AppBar("T") { Leading = l, Actions = [a] }` becomes `AppBar(Text("T"), leading: l, actions: [a])`. A string still converts, so `AppBar("Inbox")` compiles unchanged and `AppBar(Text("Inbox"))` is the same call written out.
- **Actions are any nodes, with no cap.** `AppBar.Actions` is `IReadOnlyList<VisualNode>?`: code that read an action as an `IconButton` casts it, and code that relied on the `ArgumentException` for a fourth action checks its own count.
- **`AppBar.Title` is a `VisualNode`.** Code that read `bar.Title` as a `string` keeps the string it passed.
- **The title's heading is its box.** A text title is still an `h1`, now around the title's `span`; a title that holds a `Row` or another box is a `div` with `role="heading"` and `aria-level="1"`.
- **`NavItem`'s icons are nodes.** `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`: `new NavItem(Icons.Mail, "Inbox")` becomes `new NavItem(Icon(Icons.Mail), "Inbox")`, and `Deconstruct` yields nodes. Nothing converts an `Icons` value to a node. Code that drew `Icon(item.Icon, …)` draws `item.Icon`, which the bar and the rail hand the tint and the icon size.
- **`MergeSemantics` takes `headingLevel`.** `MergeSemantics(child, headingLevel: 1)` is one heading of that level, from 1 to 6 (anything else throws); the factory mirrors it.
- **`NavigationRail`'s `leading` is a constructor parameter**, after `destinationBuilder`: `new NavigationRail(items, s) { Leading = l }` becomes `NavigationRail(items, s, leading: l)`.

### A `[ServerAction]` or `[ServerOnly]` on an accessor is refused (EQ2019)

Compile error `EQ2019`, at the accessor's keyword. A `[ServerAction]` on a getter, a setter, an indexer's accessor or an event's `add` or `remove` (an interface's default ones and `[method: ServerAction]` on a field-like event included) was accepted and meant nothing: no stub was written, the server registered the accessor as an action, and the browser got the accessor's body, or lost it, in silence. A `[ServerOnly]` on a property's or an indexer's accessor, an interface's default ones included, crossed with its server code. Move the code into a `[ServerAction]` method and call that, or into a `[ServerOnly]` method called from server code, or take the mark off. `[ServerOnly]` on an event's `add` or `remove` is still how that accessor stays on the server.

Beside it, a default interface event now crosses (it was dropped in silence), a subscription through an interface or a virtual event whose accessor stays on the server is refused with EQ2010, and an indexer, an ordered static or a computed property of an abstract component base or a primitive component is written to its twin.

### A shortcut's focus scope and enabled are factory arguments

```csharp
Shortcut(child, chord, Save, focusScoped: true, enabled: canSave)   // was new Shortcut(child, chord, Save) { FocusScoped = true, Enabled = canSave }
```

`Shortcut`'s `FocusScoped` and `Enabled` are read-only, set by its constructor and by `UI.Shortcut`, which mirrors it,
so an initializer that set them meets CS0200: pass them as arguments. `LabelPart` takes `namesContainer` the same way,
false by default, so a call that does not name it compiles unchanged. (#2155)

### `Semantics` and `CustomScrollView` are in scope in every file

`UI.Semantics(child, label)` and `UI.CustomScrollView(slivers, …)` join the factories every file has in scope, so an
app that declares its own `Semantics` or `CustomScrollView` component meets an ambiguity (CS0121) where it calls one
after upgrading: rename the app's component, or call it as `MyApp.Semantics(...)`. `IVisualNodeVisitor` gains a visit
for `Semantics`; an app that implements the visitor adds it. (#2162, #2154)

### What answers differently

- **`ListView` is a stateless component** that composes a `CustomScrollView` of one `SliverList`. Its `AdoptConfig`
  override is gone, and a tree read by type finds the `CustomScrollView` between the `ListView` and its `ScrollView`.
  Its window is the cache region's, as Flutter's is: the far edge builds one row fewer, a row that was always out of view.
- **A calendar on a server that runs on Windows heads its columns with the short day names**, CLDR's short width, as
  on macOS and Linux: "Su Mo Tu" in en-US and "dom. seg. ter." in pt-PT, where it read single letters, "S M T" and
  "D S T". The SDK carries the table, so the host no longer decides it, and `CalendarNames.DayNamesShortFor(culture)`
  answers it for any culture. A test that pinned a Windows header's letters pins the short names.

## To 0.2.0-preview.79

**What got simpler.**
- **A block moved over a grid:** `DropZone` and `DragItem` carry a block over an area by pointer, finger and keyboard and land it where it is dropped, snapped to the zone's steps, so a week's event moves to another time and another day, on the web and on Photon ([DropZone](ListsAndData#dropzone-a-block-lands-where-it-is-dropped)).
- **A field that takes a negative value types one:** a `NumberInput` or a `MoneyInput` keeps its unsigned pad only when its `min` is zero or more, so every field that hands on a negative value opens a keyboard with the minus.
- **A line across a stack on Photon:** a box anchored at both the start and the end of a stack takes the width between them, as it does in the browser ([Components](Components)).

### A number field with no `min` opens the minus

```csharp
NumberInput(count, onChanged, title, min: 0)   // a count or a price that is never negative keeps its pad
```

A `NumberInput` or a `MoneyInput` with no `min`, or with only a negative `max`, hands on a negative value, and now
opens a keyboard with the minus: `NumbersAndPunctuation` on iOS, a signed pad on Android, the text keyboard on the
web. A field that is never negative says `min: 0` to keep its digits or decimal pad. (#2115)

### `DropZone` and `DragItem` are in scope in every file

`UI.DropZone(child, id, onDropped, …)` and `UI.DragItem(child, id)` join the factories every file has in scope, so an
app that declares its own `DropZone` or `DragItem` component meets an ambiguity (CS0121) where it calls one after
upgrading: rename the app's component, or call it as `MyApp.DropZone(...)`. `IVisualNodeVisitor` gains a member for
each new node; an app that implements the visitor adds them. (#2117)

### What reads differently

- **A value field is never autocorrected on the web:** every single-line entry of a kind but `Text` writes
  `autocorrect="off"` beside `spellcheck` and `autocapitalize`, so Safari stops autocorrecting a value and offering
  words over its keyboard, as Photon already did. (#2115)
- **A sortable list's keyboard carry leaves the next Space to its button:** after a carry dropped by Enter or put
  back, the next Space anywhere on the page pressed nothing once; it presses its button now. A carried item, a
  sortable list's too, stays dimmed while the app builds again at each place it is told of. (#2117)
- **On Photon, a box anchored at both the start and the end of a stack spans them:** a box with no width of its own
  takes the width between its anchors, where it kept its content's, which drew nothing for a line. A button or a link
  inside still keeps its own width, as on the web. (#2125)

## To 0.2.0-preview.78

**What got simpler.**
- **A page drawn for a cookie is tested as it is drawn:** `HydrationOptions.Cookies` names the cookies the browser holds, and `HydrationAssert` keeps the ones each redirect sets, so the page and its server actions see them ([Testing](Testing)).
- **A value below zero on a phone:** a `NumberInput` or a `MoneyInput` whose `min` is below zero opens a keyboard with a minus on every phone, and `TextEntryKind.SignedNumber` and `SignedDecimal` ask for it on any text entry.
- **An upload's refusal in the page's language:** a refused file's row and the server's answer say why in the page's culture, with the formats and the size named as the area's hint names them ([Uploads](Uploads)).

### `UploadPolicy.RefusalOf` answers the rule, not a sentence

```csharp
UploadRefusal? refusal = policy.RefusalOf(name, size);   // was a string?
string? words = refusal is { } rule ? SdkStrings.UploadRefused(policy, rule) : null;
```

`RefusalOf` answers the rule the file breaks, `UploadRefusal.Format` or `UploadRefusal.Size`, and
`SdkStrings.UploadRefused(policy, refusal)` says it in the current culture. A failed `Upload` names the rule in
`Refusal`, and its `Error` is null when its policy refused the file, so a row that showed `Error` shows the
refusal's words when `Refusal` is set ([Uploads](Uploads)). (#2026)

### What reads differently

- **A refused upload reads in the page's culture,** on the page and from the server: "Only STL, OBJ, 3MF files are
  accepted here." and "The file is larger than the 250 MB accepted here." on an English page, where it named the
  extensions with their dots and the size in bytes, in English on every page. The protocol no longer refuses a file
  past the largest policy's size before the policy is asked. (#2026)
- **A number or money input whose `min` is below zero opens another keyboard:** `NumbersAndPunctuation` on iOS, a
  signed number pad on Android, and `inputmode="text"` on the web, where it was `numeric` or `decimal`. One that
  takes no sign keeps its pad. (#2077)
- **`HydrationAssert` follows a page's redirects itself,** and the page, its window and its server actions carry the
  cookies each answer set. (#2102)

## To 0.2.0-preview.77

**What got simpler.**
- **Dialogs, menus and notices:** one dialog, one toast or one menu takes a style of its own, laid over the theme's for that instance alone, and a menu draws its items as the app likes while a reader still hears their labels.
- **A page that frames another is tested:** `HydrationAssert` hydrates a page that draws a `WebFrame`, and the frame stays empty: nothing is fetched from its address ([Testing](Testing)).

### Dialogs, menus and notices take a style of their own

```csharp
ContextMenu(child, items, onSelect, enabled: false)   // was ContextMenu(child, items, onSelect, false)
```

Thirteen components take their family's slot record as `style:` ([A component's own style](DesignSystem#a-components-own-style)):
`Avatar`, `Badge`, `EmptyState`, `Banner`, `Toast`, `CookieConsent`, `Dialog`, `BottomSheet`, `Drawer`, `Menu`,
`ContextMenu`, `Popover` and `Tooltip`. Each constructor gains it as an optional trailing parameter, and each
factory takes it in the constructor's place. `UI.ContextMenu` also takes `itemBuilder`, both ahead of its
`enabled` tail, so a call that passes `enabled` by position meets a type error, and naming it is the fix. `Menu`
and `ContextMenu` take an `itemBuilder` ([a menu's items take a builder](Interaction#a-menus-items-take-a-builder)),
and `UI.Menu`, `UI.Popover` and `UI.BottomSheet` are new.

### What answers differently

- **A `WebFrame` is served at its size.** A frame of a fixed width or height, or as tall or as wide as the window
  less an inset (`SizeValue.WindowMinus`), is written by the server with that size, and a fixed one with
  `flex-shrink: 0`, as the browser writes it. Before, the server left them out and the frame took its size only
  once the page hydrated, so a test of the page named the frame's `class` as drawn otherwise. (#2097)

## To 0.2.0-preview.76

**What got simpler.**
- **A field's title, helper and error are content:** `TextInput`, `FormInput`, `NumberInput`, `MoneyInput` and `DatePicker` take a `title:` that is a node, so a `Row` with an `Icon` and a `Text` is the title, and the field is named by the words it draws. `helper:` and `error:` take a node too, and a string still works in all three ([Components](Interaction#a-fields-title-helper-and-error-are-content)).
- **A name that is not drawn:** `semanticLabel:` names a field with a string the screen never shows, for a form that lays its labels in a cell of its own.
- **A `Select` and a `FileUpload` take a node** for what their closed field and their drop area show: `hint:` and `title:`.
- **`NumberInput` and `MoneyInput` take `style:`,** an `InputTheme` handed to the `TextInput` they draw.
- **A field's edits can pass through a rule:** `TextInput` and `FormInput` take a `formatter:`, an `ITextInputFormatter`, and `MaskFormatter` is the SDK's, a mask in .NET's own `MaskedTextProvider` language that answers what .NET answers. The web and Photon start asking it in the next pull requests of #1966.
- **A button, a chip or a check:** what it shows is a node, a row with an icon or a component of the app's
  own, drawn in the control's look and naming it on both targets ([Components](Components)).
- **Lists, cards and tables take a style of their own:** one row taller, one card with a thicker border, one
  table with roomier rows, and a list's style reaches the rows inside it. A table draws its headings and its cells
  with builders of yours ([Components](FieldsAndStyles#a-style-of-your-own-for-lists-cards-and-tables)).
- **A list row, a section or an action:** a row's title and subtitle, an accordion section's header and a swipeable
  row's revealed action are nodes, drawn in their component's look and naming it on both targets
  ([Components](Interaction#a-list-row-a-section-or-an-action-shows-the-apps-own-content)).
- **A framed page talks to the page around it:** `WebFrame` takes `onMessage:` and `post:`, the framed page takes
  `IFrameHost`, and `AllowFrameHostOrigins` (or `EQuantic:FrameHost:AllowedOrigins`) names the pages that may frame
  the app's pages and be heard ([Talking to the framed page](LayoutLinksAndOverlays#talking-to-the-framed-page)).

A field's `label:` is now `title:` (a node) for what is drawn, and `semanticLabel:` for a name that is not drawn.

### A field's `label:` is `title:`

```csharp
TextInput(email, SetEmail, title: "Email")                         // was label: "Email"
NumberInput(count, SetCount, title: "Seats", unit: "pcs")          // was label: "Seats"
MoneyInput(amount, SetAmount, title: "Price", currency: usd)       // was label: "Price"
DatePicker(day, ChooseDay, title: "Delivery day")                  // was label: "Delivery day"
TextInput(email, SetEmail, title: Row(children: [Icon(Icons.Mail), Text("Email")]))
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` and `DatePicker`. A call that named `label:` meets a compile
error that points at `title:`, and the word is gone from these fields on purpose: `Label` is the accessible name in
this vocabulary, and the field's drawn words are content. A call that passed the label by position compiles
unchanged. The title is drawn above the field in the Label role and the secondary colour, unless the node names its own look.

### `labelHidden:` is `titleHidden:`

```csharp
DatePicker(day, ChooseDay, semanticLabel: "Delivery day", titleHidden: true)   // was label: "Delivery day", labelHidden: true
```

On `TextInput`, `DatePicker` and `DateTimePicker`, and `LabelHidden` is `TitleHidden` on the component. A hidden title
draws nothing, so the field must have a `semanticLabel`: a hidden title with none is refused at build with an
`InvalidOperationException` that names `semanticLabel`. A prefix or a suffix follows the `semanticLabel` in
parentheses (`Price (€)`), and beside a title it is read where it stands.

### A `TimePicker`'s `label:` is `semanticLabel:`

```csharp
TimePicker(at, ChooseTime, title: "Pickup time", semanticLabel: "Pickup time")   // was label: "Pickup time"
```

The `label:` of a `TimePicker` was never drawn, so it is now `semanticLabel:`, and the picker gains `title:`, drawn
above it as a field's title is. A picker's drawn title names it, a component of your own included, so the app does not
repeat the title's words in `semanticLabel`. `semanticLabel` names the picker over the title, and a picker with neither
is named by the SDK's "Choose a time".

### A `DateTimePicker`'s `dateLabel:` is `dateTitle:`, and its `timeLabel:` is `timeSemanticLabel:`

```csharp
DateTimePicker(when, ChooseMoment, dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
// was dateLabel: "Day", timeLabel: "Time"
```

`dateLabel:` was drawn and becomes `dateTitle:`. `timeLabel:` was never drawn and becomes `timeSemanticLabel:`, and
`timeTitle:` is new and drawn above the time. The same holds as for the `TimePicker`: the titles name the two
pickers, and `dateSemanticLabel` and `timeSemanticLabel` name them over the titles.

### A `Select`'s `placeholder:` is `hint:`

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: Choose, hint: Text("Pick a plan"))   // was placeholder: "Pick a plan"
```

`hint:` is a node, what the closed field shows before a choice. Its default is the SDK's localized word.

### A `Select`'s `label:` is `title:`, and `LabelHidden` is `TitleHidden`

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: Choose, title: Row(children: [Icon(Icons.Map), "City"]))   // was label: "City"
Select(options: Names, selectedIndex: chosen, onChanged: Choose, semanticLabel: "City", titleHidden: true)   // was label: "City", LabelHidden = true
```

`title:` is a node, drawn above the field in the Label role and the secondary colour, and it names the combobox by the
words it draws. `semanticLabel:` is a string that is never drawn, and it names the combobox over the title. A call
that named `label:` meets a compile error that points at `title:`, and a call that passed the label by position
compiles unchanged. `LabelHidden` is `TitleHidden` (`titleHidden:` on the factory), and a hidden title with no
`semanticLabel` is refused at build. A title or a `semanticLabel` of nothing but spaces is none.

### A `FileUpload`'s `label:` is `title:`

```csharp
FileUpload(policy, Save, title: "Drop the model here", hint: Text("STEP or STL, up to 50 MB"))   // was label: "Drop the model here"
```

`title:` and `hint:` are nodes, and a string still works.

### `TextEditingValue` is in `eQuantic.UI.Primitives`

```csharp
using eQuantic.UI.Primitives;                     // was using eQuantic.UI.Native.Components;
host.UpdateEditingValue(TextEditingValue.Collapsed("hello", 5));
```

`eQuantic.UI.Native.Components.TextEditingValue` moved to `eQuantic.UI.Primitives` with the same members, since a text
entry's formatter answers one on every target now. Only a shell or a test names it: name it from
`eQuantic.UI.Primitives`.

### Buttons, chips, checkboxes and radio groups take the developer's own content

```csharp
Button(child: "Pay")                                  // was Button(label: "Pay")
Chip(child: "Income")                                 // was Chip(label: "Income")
Checkbox(on, onChanged, title: "Remember me")         // was Checkbox(on, onChanged, label: "Remember me")
RadioGroup(plans, selected, onPicked, title: "Plan")  // was RadioGroup(plans, selected, onPicked, label: "Plan")
```

`Button`, `FormSubmit` and `Chip` take `child:` and `Checkbox` and `RadioGroup` take `title:`, each a node, where they
took `label:`, and the members are `Child` and `Title`. A call that passes the words by position compiles unchanged,
since a string converts to a node. One that names `label:` meets CS1739 and names `child:` or `title:` instead, and
code that read `.Label` from one of them reads `.Child` or `.Title`. A radio group is named by its title through the
part beside it, so its element carries `aria-labelledby` where it carried `aria-label`, and so does a titled
checkbox, named by its title, which is the part inside it.

### Lists and tables take a style of their own

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new DataTable(columns, rows, headerBuilder: i => Text(columns[i].Header))
```

`Accordion`, `Divider`, `List`, `ListDetail`, `ListItem`, `SwipeableRow`, `Card`, `Table` and `DataTable` gain
`style:`, and the tables their builders, each an optional parameter after the ones they had, as are the factories'
of `Card`, `Divider`, `ListItem` and `ListDetail`. A call compiles unchanged.

### A list row, a section and an action take the developer's own content

```csharp
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)   // was actionLabel: "Archive"
```

`ListItem`'s `title` and `subtitle`, `AccordionItem`'s `Title` and `SwipeableRow`'s `actionTitle` are nodes. A call
that passes the words by position compiles unchanged, since a string converts to a node. One that names `actionLabel:`
names `actionTitle:`, and code that read `ListItem.Title`, `ListItem.Subtitle` or `AccordionItem.Title` as a string,
or `SwipeableRow.ActionLabel`, reads a node (`ActionTitle`). A pressable row is named by its title and its subtitle
together, so its accessible name gains the subtitle's words.

### The `WebFrame` factory takes `onMessage:` and `post:`

`UI.WebFrame` gains `onMessage:` and `post:` after `cornerRadius:`, both optional. A call compiles unchanged, and
only an assembly compiled against 0.2.0-preview.75 that calls the factory meets the new signature, which a rebuild
settles.

### What answers differently

- **A control with its own label is claimed against label parts only.** A `DescriptionPart` still describes it when
  it is the only control in its node and no nearer part reached it. So a dialog's `DescriptionPart` that stands in
  the same node as a `TextEntry` that names itself now describes the field and no longer the dialog. A description
  beside the field's own node stays the dialog's, and so does one beside two fields that name themselves.
- **A field's name comes from its `semanticLabel` when it has one,** and otherwise from the words its title draws.
- **A `Select`'s title is read where it stands,** as a field's title is. Before, the drawn label was left out of the
  reading and the combobox carried the words alone. Now a screen reader meets the title's words, then the combobox named
  by them.
- **A `WebFrame` is pressed.** A frame in a row or a column that paints nothing inherited its `pointer-events: none`,
  so a press inside the framed page went to the page behind it. It takes the pointer now, as a scroll view does, in
  the server's markup and in the browser.

## To 0.2.0-preview.75

**What got simpler.**
- **Buttons, selection controls and progress:** one button, one checkbox or one bar takes a style of its own, laid over the theme's for that instance alone, and a radio group draws its options as the app likes while a reader still hears their names.
- **Fade:** any subtree fades along a gradient of opacities, linear or radial, with any number of stops resolved as CSS resolves them, on the web and on Photon alike: `OpacityMask(new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]), child)`, with no CSS ([Fading a subtree](Styling#fading-a-subtree)).
- **A decoration past its surface:** a `Positioned` at negative offsets, as a `Stack`'s first child, paints behind the content and past the stack's edges, and `Clip` on the surface cuts it at its rounded corners ([A decoration past its surface](Styling#a-decoration-past-its-surface)).

- **Pickers on a phone:** a `DatePicker` opens its calendar in a sheet from the bottom edge in a compact window, and in
  its anchored panel from a medium window up, with nothing to write ([Components](Components)).
- **The week's first day:** `Calendar`, `DatePicker` and `DateTimePicker` take `firstDayOfWeek:`, so a pt-PT app can
  start its weeks on Monday without changing its culture.
- **Server Action validation:** a Server Action checks its arguments' DataAnnotations before it runs and refuses an invalid call with `400`, and a form shows the refusal on its fields with no line of the page's ([Validation before an action runs](ServerIntegration#validation-before-an-action-runs)).

### Buttons, selection controls and progress take a style of their own

```csharp
Switch(on, onChanged, label: "Dark mode")               // was Switch(on, onChanged, "Dark mode")
Slider(value, onChanged, min: 0, max: 10)                // was Slider(value, onChanged, 0, 10)
ProgressBar(value, Variant.Primary, label: "Uploading")  // was ProgressBar(value, Variant.Primary, "Uploading")
Checkbox(on, onChanged, "Remember me", disabled: true)   // was Checkbox(on, onChanged, "Remember me", true)
```

Eleven components take their family's slot record as `style:` ([A component's own style](DesignSystem#a-components-own-style)):
`Button`, `FormSubmit`, `IconButton`, `Chip`, `Checkbox`, `RadioGroup`, `Switch`, `Slider`, `ProgressBar`,
`PullToRefresh` and `Skeleton`. Each constructor gains it as an optional trailing parameter, and each factory
takes it in the constructor's place, which is ahead of the tail four factories had for their initializer
(`Switch`'s `label`, `Slider`'s `min`, `ProgressBar`'s `label`, `Checkbox`'s `disabled`). A call that names
those arguments, as most do, compiles unchanged. One that passes them by position meets a type error on the
first, and naming it is the fix. `RadioGroup` also takes an `optionBuilder`
([its options take a builder](Interaction#a-radio-groups-options-take-a-builder)).

### `SemanticNode` carries `Description`

`SemanticNode` gains a trailing `Description`, the words of the part that describes a dialog, a group or a field, which also carries a text entry's own description (#1916). A call that passes its arguments by position does not move. A deconstruction of a `SemanticNode` into variables takes one more, `description`, after `invalid`.

### On the native track, experimental: `PhotonRealizer.Realize` takes a stop cache and the frame to recycle

`Realize` gains an `opacityStopCache` parameter, after `patternCache`: the cache a host keeps across frames so each mask's stops are uploaded once. A host that calls it directly passes one `OpacityStopCache` for its window's life. A call that passed the arguments after `patternCache` by position names them instead.

It also gains `discarded`, after `sizedLike`: the frame before last, which a host that recycles its frames hands back so the next frame fills that frame's region lists instead of allocating new ones (#2008). A host that keeps its frames passes nothing. A call that passed the arguments after `sizedLike` by position names them instead.

Everything else the fade brought (#1938) only adds: `OpacityMask`, the two gradients, `OpacityStop`, `RadialExtent`, and the kind each mask and each pattern names (`GradientKind`, `PatternKind`), which is how one held in a page's state comes back as the kind it was.

### For whoever hosts the compiler

`HydrationSpec.Of` and `HydrationSpec.Members` take an optional last `wrote` callback, told each type whose twin the spec names (#830). The compiler is a tool, and its surface is never promised.

### `Calendar`, `DatePicker`, `DateTimePicker` and `BottomSheet` take one more parameter

```csharp
DatePicker(day, ChooseDay, calendarStyle: style, firstDayOfWeek: DayOfWeek.Monday, semanticLabel: "Day", titleHidden: true)
```

Each constructor gains its parameter last, `firstDayOfWeek` (`DayOfWeek?`) and, on `BottomSheet`, `label`
(`string?`), so no call that passed arguments by position moves. The `DatePicker` and `DateTimePicker` factories
take `firstDayOfWeek` before `titleHidden`: a call that passed `titleHidden` by position names it.

### A Server Action refuses an invalid argument before it runs

An action whose arguments carry DataAnnotations now refuses an invalid call with `400` before it runs, and its body never sees the value. Drop the hand-written validation of the same rules. Where an action must accept an invalid model, a draft saved half filled, take a type without the attributes.

### A failed validation throws `ServerValidationException`

A page that caught the plain error of a failed action call now meets `ServerValidationException` (`eQuantic.UI.Primitives`) for a validation refusal: `Message` is the problem's title and `Errors` the messages, each with the path of its field. Any other failure throws as it did.

```csharp
try { await Save(patient); }
catch (ServerValidationException refusal) { /* refusal.Errors */ }
```

### `ApplyServerErrors` keeps an error that names no field

A server error whose path names no field now reaches `SubmitError`; it was dropped, and the form refused to submit without saying why. `FormController.ApplyServerErrors` puts it there, after the `formError` when one is passed, joined by a space, and so does `SubmitAsync` with a Server Action's refusal. A page that called `ApplyServerErrors` with errors for fields it does not draw now shows them as the form's error: drop those errors, or draw their fields.

### What answers differently

- **A calendar's header reads the culture's short day names**, .NET's `ShortestDayNames`, where it read the
  abbreviated ones: "Su Mo Tu" in en-US, "di lu ma" in fr-FR, "So. Mo. Di." in de-DE and "dom. seg. ter." in pt-PT,
  whose abbreviated names were whole words cut to "domi…". A test that pinned a header's names pins the short ones.
- **A culture switched in the browser while its data could not be fetched** heads a calendar with `Intl`'s
  abbreviated names until the next request carries the data, since `Intl` has no short width
  ([Localization](Localization)).
- **An app's own `ColorToken` with a More pair steps up on the web** under the system's higher contrast, as it did
  on Photon, whether or not the theme states a More palette of its own (#1951).
- **An image in a dark Photon window draws its `DarkSource`**, as the web shows it, where it drew `Source` (#1945).

## To 0.2.0-preview.74

**What got simpler.**
- **Texture:** a box paints a list of patterns behind its content, a grid, a vector tile or a raster tile, each repeated per axis, placed and clipped as the design says, and attached to the box or to the window. The brand's desk is `Patterns = [new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }]`, with no CSS ([Tile artwork behind a surface](Styling#tile-artwork-behind-a-surface)).
- **Navigation:** `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` and `PageIndicator` take a `style:` of their own, and the tab bar, the bottom bar, the rail and the breadcrumb take a builder for what they repeat ([Components](Components)).
- **Text direction:** on the web, an icon, a drag and a key follow the direction the page reads, with nothing to write:
  - `Icons.ChevronLeft` and `Icons.ChevronRight` turn where the page reads right to left;
  - a horizontal drag (a `Switch`, a `SwipeableRow`, a `Slider`, a column's resize edge) and a horizontal sortable list count toward the end;
  - the Left and Right arrow keys of `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` and `TreeView` mean previous and next in reading order.

### `BoxStyle.Pattern` is `BoxStyle.Patterns`, a list

```csharp
new BoxStyle { Patterns = [new GridPattern(24, theme.Border)] }   // was Pattern = new GridPattern(24, theme.Border)
```

`BoxStyle.Pattern`, one `GridPattern?`, is gone. `Patterns` is an `IReadOnlyList<Pattern>?` painted in order, the
last on top, above the background colour and below the glow and the gradient. A `GridPattern` is now one kind of
`Pattern` beside `DrawingPattern` and `ImagePattern`, and carries the members they share (`Area`, `ClipTo`,
`Attachment`). Code that read `style.Pattern` tests the list's items instead:

```csharp
if (style.Patterns?.OfType<GridPattern>().FirstOrDefault() is { } grid) { /* grid.Cell, grid.Color */ }
// or, for one item:  pattern is GridPattern grid
```

### `TokenCss.GridPattern` and `GridPatternSize` are gone

The web wrote a grid through these two helpers. Every pattern kind is now written by the realizer's own layer list, so neither has a caller. Code that built a grid's CSS with them sets `BoxStyle.Patterns` instead.

### On the native track, experimental: `PhotonRealizer.Realize` takes a tile cache

`Realize` gains a `patternCache` parameter, the cache a host keeps across frames so each tile is composited once. A host that calls it directly passes one `PatternTileCache` for its window's life.

### `IconGlyph` gains `MatchTextDirection`

`IconGlyph`'s positional constructor and its `Deconstruct` gain a trailing `MatchTextDirection`. It follows `EvenOdd`, which 0.2.0-preview.73 added. A call with six arguments still compiles. A deconstruction into six variables does not, and takes a seventh:

```csharp
var (name, path, style, box, width, evenOdd, _) = glyph;
```

### `NavigableKeys.Move` takes the direction

`NavigableKeys.Move(key, shift)` is gone. Only an app that maps keys itself calls it. Pass the direction the element reads:

```csharp
var move = NavigableKeys.Move(key, shift, TextDirection.LeftToRight);
```

### `AdjustableKeys.Step` takes the direction

`AdjustableKeys.Step(key, role)`, which 0.2.0-preview.73 added, is gone. Only an app that maps keys itself calls it. Pass the direction the element reads:

```csharp
var step = AdjustableKeys.Step(key, role, TextDirection.LeftToRight);
```

### `Breadcrumb`, `Pagination` and `PageIndicator` have factories

```csharp
var pages = eQuantic.UI.Components.Pagination.Pages(pageCount, current);   // was Pagination.Pages(pageCount, current)
```

The three now have a factory in `UI`, as every other component does, so where the declarative surface is imported the factory's name stands for the type's. A static of the type is then reached through its namespace: `Pagination.Pages`, `Pagination.Window`, `Pagination.AlwaysShow` and `PageIndicator.MaxDots`. The compiler says so (CS0119) wherever one is read by its simple name. `new Pagination(…)` and the factory both still compile, and the widened constructors only append their new parameters, so no call that passed arguments by position moves.

### `Select` takes its `label`, and `SemanticNode` carries `Invalid`

`Select`'s constructor and its factory gain a trailing `label`, the name a screen reader gives the field (#1936). `SemanticNode` gains a trailing `Invalid`, which a field whose value fails its validation sets (#2004). A call that passes its arguments by position does not move. A deconstruction of a `SemanticNode` into variables takes one more, `invalid`, after `treePlace`.

### On the native track, experimental: one window entry point, and a gradient states how it mixes

- `RhiRenderer.Encode(displayList, commands)` is gone. A custom backend calls `RhiRenderer.Render(displayList, frame)` with an `IRhiFrameTarget`, which both windows and the offscreen path now go through, layers included (#1965). `RhiRenderer.Blur` is no longer public.
- `Paint.Linear` and `Paint.Radial` take a `GradientInterpolation`: `Premultiplied`, as the browser mixes a gradient's stops, or `Straight` (#1996).

### What answers differently

- **A grid on Photon is placed in the padding area and clipped to the box's rounded corners**, as the web already
  did. It ignored the border and the corners.
- **A back link that picked `Icons.ChevronRight` from `context.TextDirection` is flipped twice.** The Localization page used to teach that choice. Draw `Icons.ChevronLeft` and let it turn.
- **A horizontal `ScrollView`'s `Offset`, `ScrollRequest` and `OnScrolled` count from the start** under right to left on the web, where they counted from the left. Nothing changes for left to right.

## To 0.2.0-preview.73

**What got simpler.**
- **Content and layout:** a text and an icon inside a box take the look the box states, so a component can take its content as a node and a `string` you pass still draws as its own text did. A `LayoutBuilder` builds its child against the room its parent gives it, and `ConstrainedBox` holds constraints of your own.
- **Text direction:** an app in a right-to-left culture reads right to left on the web, and the page writes its `dir` beside its `lang`.
- **Gestures:** a gesture of your own is a `GestureRecognizer` hosted by a `RawGestureDetector`, and it competes for the pointer with the SDK's in one arena.
- **Inputs and pickers:** twelve of them take a `style:` of their own, and `Select` and `SegmentedControl` take a builder for what they repeat.
- **Uploads and Server Actions:** a `FileUpload` sends many files at once, and an app on several instances keeps its uploads where `UseStorage<T>()` says. A Server Action states how long the browser waits for it (`[ServerAction(TimeoutSeconds = 120)]`).

### `Text` and `Icon` name their look optionally, and a `string` is a node

```csharp
text.Under(content)        // the look in effect, a server-only member; was text.Role / text.MaxLines / text.Align
icon.SizeUnder(content)    // was icon.Size
EffectiveTypeStyle.Resolve(...)   // takes the look in effect
```

`Text.Role` is now `TypeRole?`, `Text.MaxLines` is `int?`, `Text.Align` is `TextAlignment?` and `Icon.Size` is
`float?`: null means the node names none and takes the nearest box's `BoxStyle.Content`, else `BodyL`, no limit,
start and 24. The `Text` constructor's old signature is replaced. A reader of the tree (a realizer, a test) that read
the property now reads `text.Under(content)` or `icon.SizeUnder(content)`, and `EffectiveTypeStyle.Resolve` takes
the look in effect. The Email target refuses a line limit a box states, as it refuses one a text states. Nothing
to change in source for a tree that only builds nodes: it draws as before ([A look the content
inherits](Styling#the-look-the-content-inherits)).

### The inputs' and pickers' factories take `style` before `labelHidden`

```csharp
UI.TextInput(value, onChanged, "Name", labelHidden: true)   // a positional labelHidden is now named
UI.SegmentedControl(segments, index, onChanged, stretch: false)
```

Every input and picker widened with `style:` (an `InputTheme`, a `SegmentedTheme` or a `CalendarTheme`), and
`DatePicker` and `DateTimePicker` with `calendarStyle:`. In the factories of `TextInput`, `DatePicker` and
`DateTimePicker` the new parameters stand before `labelHidden`, and in `SegmentedControl`'s `style` and
`segmentBuilder` stand before `stretch`, so a call that passed one of those by position no longer compiles
(CS1503): name it. A call that names its arguments, or stops before them, changes nothing.

### `IconGlyph` carries its fill rule

```csharp
var (name, path, style, viewBox, strokeWidth, _) = glyph;   // was five outputs
```

`IconGlyph` gains a sixth member, `EvenOdd`, which Photon now fills by as the web does. Its constructor takes it
as an optional last argument, so a glyph you build changes nothing. A deconstruction into five variables takes a
sixth.

### `PointerEvent` carries its time

```csharp
new PointerEvent(phase, position, kind, buttons, modifiers, pointer, scrollDelta, timeMs)
```

Each pointer event now says when it happened, `TimeMs`, which a gesture recognizer counts its deadlines from.
Only code that builds a `PointerEvent` itself, a test usually, passes the time.

### A type test against a type parameter is a build error (EQ2016)

`x is T`, `x as T`, a type pattern `T t` and a `catch (T e)` were answered as `x != null` in the browser, true for
any value. The build now refuses them, as it refuses a static generic class reached through a type argument known
only at run time (EQ2018). Pass the test in (a `Func<object, bool>`, or the `Type` to compare), or test for a
class the value is ([Diagnostics](Diagnostics)).

### What answers differently

- **A right-to-left culture mirrors on the web.** In Arabic, Hebrew or Persian the page is `dir="rtl"`, and
  padding, positions, alignment and a shift toward the end mirror. A screen that set a culture like those and was
  laid out left to right now reads right to left. Photon reads the direction and still lays out left to right.
- **`Math.Clamp` refuses a minimum above its maximum** for every number, with .NET's `ArgumentException`, where
  the browser answered the maximum.
- **A decimal cast to an integer keeps its digits**, and is checked against the type's range in .NET's words.
  `Math.Abs`, `Max`, `Min`, `Sign` and `Clamp` over a decimal answer, where they were NaN.
- **A date is read as .NET reads it.** An ISO date that does not exist, as in `2024-02-30T10:00`, is refused
  with a `FormatException`, and an ISO form after a designator, a clock or a zone is read.
- **A static generic class keeps its statics per closed type**, as C# does, where every closed type shared one set.
- **A `FileUpload` sends three files at a time** and waits out the server's `429` with `Retry-After`, where it
  started every file at once and lost those past the server's limit.
- **`TokenCss.Padding` answers `string?`.** It is null for no padding, and for a padding whose start and end
  differ, which `PaddingInline` and `PaddingBlock` write instead, so it mirrors under `rtl`.

## To 0.2.0-preview.72

**What got simpler.** Arithmetic answers in the browser what it answers on the server:
- an `int` and a `long` wrap where .NET wraps them, with no `unchecked` written;
- `Enumerable.Sum`, `Abs` and `CopySign` throw where .NET throws.

So a rule ported from the server, such as a hash, a total or a checksum, gives the same number on both sides.

A dialog gives the focus back to the control that opened it, on the web and on Photon. When that control is gone, the focus goes to the control in its place, so a keyboard user who deleted a row lands on the next one. Photon's dialogs take the focus when they open and keep Tab inside.

Every project an app references now gets its components' factories, and `Uri`'s escaping is .NET's.

### `ICodeSurfaceModel` and `ISheetSurfaceModel` gain `ClaimsEscape`

Only an app that writes a code or sheet engine of its own implements these interfaces. It adds one member, which answers whether Escape is the surface's own right now: something of its own is open, such as a completion list or a cell being edited. A dialog around the surface then leaves Escape to it.

```csharp
public bool ClaimsEscape(KeyboardConvention convention) => _completionOpen;
```

It answers without doing anything. The surface's keymap handles the Escape itself.

### What answers differently

- **An `int` or a `long` that overflows wraps** in the browser as it does on .NET, `unchecked` written or not. Code that leaned on the old browser-only behavior, where `int.MaxValue + 1` kept counting to 2147483648, now meets .NET's `int.MinValue`. Use `long`, or `checked` to have the overflow throw.
- **`Enumerable.Sum` over `int` or `long` throws `OverflowException`** past the type's range, as on .NET, inside `unchecked` too. Sum as `long` (`xs.Sum(x => (long)x)`) where totals can be large.
- **`Math.Abs` and `CopySign` of a signed integer's `MinValue` throw**, as on .NET.
- **`Uri.EscapeDataString`, `EscapeUriString` and `UnescapeDataString` are .NET's.** A link built with them reads the same after the page hydrates, and a malformed escape no longer throws in the browser.

## To 0.2.0-preview.71

**What got simpler.** The SDK writes what an app kept by hand. A neutral `.resx` with no `Designer.cs` beside
it gets its accessor class from the build, so a catalog is the `.resx` alone; the SDK's version is written once,
in `global.json`; and the components of a project the app references get factories like the app's own, so
`Wordmark()` composes a library's component as it composes a page's. A page carries only the strings it reads and,
once hydrated, only the arm of an adaptive node the window resolves, and a `GlobalKey` keeps a stateful
component's state when a resize moves it to another parent. `HydrationAssert.PageAsync(factory, "/catalogue")`
fails a test where a page would break only once it hydrates. A middleware or a configuration reader no component
names needs no `[ServerOnly]` any more. A field can leave its label out of the drawing (`labelHidden`), an
`Image` frames a photograph (`FocalPoint`, `Zoom`), a `Link` opens beside the page (`opensBeside`),
`Navigator.OpenAsync` and `DownloadAsync` open what an action answered, and a date is written and read in the
calendar of its culture.

### `EQuanticUIVersion` is the SDK's own (EQ4010)

```xml
<!-- Directory.Build.props: delete the line -->
<EQuanticUIVersion>0.2.0-preview.70</EQuanticUIVersion>
```

```json
// global.json: the one place the version is written
{ "msbuild-sdks": { "eQuantic.UI.Sdk": "0.2.0-preview.71" } }
```

The SDK pins its packages to its own version, the one `global.json` names. A project that sets
`EQuanticUIVersion` to another version now fails with EQ4010 before the restore, naming both, where it used to
restore packages of one version under an SDK of the other and fail later in ways that named neither. Remove the
property and change the version in `global.json` alone. A project that sets it to the SDK's own version still
builds.

### The build refuses three things that broke only in the browser

- **EQ3106**, an error: a constant outside the values its parameter allows. `Icon(Icons.Star, 22)` is one: an
  icon takes `IconSize.Sm` (16), `Dense` (20), `Md` (24) or `Lg` (32), and threw when it ran with any
  other.
- **EQ1005**, an error: a type of the app's named like one of the SDK's, in a module that uses both. A module
  imports a name once, so the code that used one of them got the other in the browser. Rename the app's type.
- **EQ2011**, an error: a component member named `GlobalKey`, refused as `Key` already was, because it would
  shadow the runtime's field. Rename the member.

And one warning, **EQ3107**: a localized string read once into a `static`, which keeps the culture of the first
read. Read it where the component draws it.

### A referenced project's component named like one of the app's (EQ3102)

The components of a referenced project now get factories. When one of them is named like a component of the
app's own, the app's keeps the name and the factory, and the referenced one is reported as a warning (EQ3102)
and gets none: compose it with `new`, or rename one of the two.

### Four factories widen

`UI.TextInput`, `UI.DatePicker` and `UI.DateTimePicker` gain `labelHidden`, and `UI.Link` gains
`opensBeside`, each at the end and optional. Nothing to change in source: a call compiles as it did, and an app
recompiles against the new packages.

### Photon's `LinkRegion` carries `OpensBeside`

The native track's `LinkRegion` record gains a fourth member, so a positional deconstruction of three names
takes a fourth: `var (bounds, destination, id, opensBeside) = region;`. Only code that reads the link regions
itself meets it, and the native track is experimental (EQX0001).

---

## To 0.2.0-preview.70

**What got simpler.** A field says what it takes, and every target opens the keyboard and the autofill made
for it: `TextInput(email, setEmail, "Email", kind: TextEntryKind.Email)` is the whole of it, on the web, iOS
and Android. `MoneyInput(cents, setCents, "Price", Currency.BrazilianReal)` takes an amount in the currency's
minor units and writes and reads it in the culture, and `NumberInput(count, setCount, "Guests", unit:
"people")` takes a whole number with its unit. A carried item looks as the theme says (`SortableTheme`, or a
list's own `style`), a `TreeView` drops a node at the depth the pointer picks, and a box inside a `Pinned`
header says how it looks while the header is scrolled (`BoxStyle.Scrolled`).

### `UI.Sortable` takes `style` before `group`

```csharp
Sortable(child, "todo", onDropped, announcements, group: "board")   // by name: compiles as before
Sortable(child, "todo", onDropped, announcements, "board")           // by position: "board" is now style
```

The factory gains `style`, the list's own look laid over the theme's `SortableTheme`, right after
`announcements`, and `indent` at the end. A call that names `group` and what follows it compiles as before.
One that passes `group` by position meets a conversion error (CS1503) on the string: name it.

### The copy's shadow is the theme's

`SortPlacement.CopyShadowAlpha`, `CopyShadowBlur` and `CopyShadowOffsetY` are gone, and
`SortPlacement.Tilt(across, milliseconds)` takes the most the copy leans as a third argument. The copy a
sortable list lifts casts the theme's elevation level `SortPlacement.CopyElevation` (4) in the theme's own
colour, where it cast a fixed shadow, and leans at most `SortableTheme.MaxLean`. Only code that drew its own
copy read these: read the look with `SortPlacement.Look(theme.Sortable, own)` instead.

### `MoneyInput` and `NumberInput` are in scope in every file

`UI.MoneyInput(amount, onChanged, label, currency)` and `UI.NumberInput(value, onChanged, label)` join the
factories every file has in scope, so an app that declares its own `MoneyInput` or `NumberInput` component
meets an ambiguity (CS0121) where it calls one after upgrading: rename the app's component, or call it as
`MyApp.MoneyInput(...)`.

### Six signatures widen

`TextInput`, `FormInput` and `UI.TextInput` gain `kind`, `prefix` and `suffix`, the `Sortable` constructor
gains `style`, `UI.SortableItem` gains `depth`, and a theme's `With` gains `sortable`, each at the end and
optional. Nothing to change in source: a call compiles as it did, and an app recompiles against the new
packages. A call through a method group or a reflection lookup of the old signature is the one that notices.

---

## To 0.2.0-preview.69

**What got simpler.** Consent before analytics is what a page does unless the app says otherwise, and a
person who turns their system's contrast up gets a stronger palette, on the web and on Photon, with the app
writing nothing for it ([Contrast levels](DesignSystem#contrast-levels)). A value a whole subtree reads is
placed over it once, as an `InheritedComponent`, and read where it is needed, and a change to it builds what
read it and nothing else. On Photon a density switch builds what reads the density, where it used to build
every component. On the web and the server too, a navigation that keeps the page type builds what read the
route, and a component below `new Theme(value, child)` reads that theme. A theme slot can carry a type
style: the Photon host no longer hands the configuration binder anything a theme holds. A Paste an
app binds to a key of its own in a `CodeEditor` pastes on the web.

### An adaptive node switches at its own thresholds on every target

```csharp
new AdaptiveNode(stacked, expanded: grid) { ExpandedFrom = 1024 }   // the grid from 1024 dp, everywhere
node.ResolveWidth(windowWidth)                                      // was node.Resolve(sizeClass)
owner.Build(root, context, windowWidth, rebuildAll)                 // was owner.Build(root, context, sizeClass, rebuildAll)
```

Photon and the element tree resolved an `AdaptiveNode` by the spec's size classes, 600 and 840 dp, while
the web switched at the node's own `MediumFrom` and `ExpandedFrom`. A node with `ExpandedFrom = 1024`
drew its expanded arm on Photon from 840 dp, where the web still showed the compact one. Every target now
resolves the arm for the window's width at the node's own thresholds. `AdaptiveNode.Resolve(WindowSizeClass)`
is gone, since nothing could honour a node's thresholds through it, and `BuildOwner.Build` takes the window's
width rather than its size class: code that hosts the element tree itself passes the width it lays out at.

### A `Select` takes `groups`, and its constructor widens

```csharp
Select(IReadOnlyList<string> options, int selectedIndex = -1, Action<int>? onChanged = null, string? placeholder = null)
// is now
Select(IReadOnlyList<string>? options = null, int selectedIndex = -1, Action<int>? onChanged = null,
       string? placeholder = null, IReadOnlyList<OptionGroup>? groups = null)
```

The `Select` constructor and the `UI.Select` factory gain an optional trailing `groups`, and `options` becomes
optional, so the two earlier signatures are replaced by these. Nothing to change in source: a call that
passes the options, the index and `onChanged` compiles as it did, and an app recompiles against the new
packages. A call through a method group or a reflection lookup of the old signature is the one that notices.
A grouped `Select` writes `Select(groups: [new OptionGroup(label, names)], selectedIndex: i, onChanged: f)`;
the index counts across the groups in reading order.

### `Group` is in scope in every file, and `Text` gains a member

`UI.Group(child, label)` joins the factories every file has in scope, so an app that declares its own
`Group` component meets an ambiguity (CS0121) where it calls `Group(...)` after upgrading: rename the app's
component, or call it as `MyApp.Group(...)`. `Text` gains `ExcludeFromSemantics`, a property a reader's
walk honours by passing over the paragraph (a paragraph holding a link is read anyway); nothing in an existing call changes.

### `ContextTarget` and `ContextMenu` are in scope in every file

`UI.ContextTarget(child, onRequested)` and `UI.ContextMenu(child, items)` join the factories every file has in
scope, so an app that declares its own `ContextTarget` or `ContextMenu` component meets an ambiguity (CS0121) where
it calls one after upgrading: rename the app's component, or call it as `MyApp.ContextMenu(...)`. `Anchored` gains
`At`, and `IVisualNodeVisitor` a member for the new node; an app that implements the visitor adds it.

### `Sortable` and `SortableItem` are in scope in every file

`UI.Sortable(child, id, onDropped, …)` and `UI.SortableItem(child, id)` join the factories every file has in
scope, so an app that declares its own `Sortable` or `SortableItem` component meets an ambiguity (CS0121)
where it calls one after upgrading: rename the app's component, or call it as `MyApp.Sortable(...)`.

### `TreeView` is in scope in every file, and `SemanticNode` carries a tree item's place

`UI.TreeView(roots, …)` joins the factories every file has in scope, so an app that declares its own
`TreeView` component meets an ambiguity (CS0121) where it calls `TreeView(...)` after upgrading: rename the
app's component, or call it as `MyApp.TreeView(...)`. `SemanticNode`, the node Photon's semantics walk
hands its bridges, gains a trailing optional `TreePlace`, so its constructor and its `Deconstruct` change
shape. No app builds one; a shell or a test that does recompiles, and nothing in its source changes.

### A code surface's model says what a reader hears it hold

```csharp
public TextReading Reading => new(text, anchor, focus);   // a new member of ICodeSurfaceModel
```

A screen reader now hears a code surface as one field holding its text, on the web and on Photon, rather
than an empty field beside the lines it draws. The text comes from the model, so `ICodeSurfaceModel` has a
member more: an app that implements the interface itself (the SDK's code editor and spreadsheet already do)
answers the text a reader hears and the selection in it, in UTF-16 code units of that text.

### `UseGtm` waits for consent

```csharp
.UseGtm("GTM-XXXXXXX")                                            // waits for the visitor's consent
.UseGtm("GTM-XXXXXXX", gtm => gtm.WithoutConsent())               // loads without asking, as before
.UseGtm("GTM-XXXXXXX", gtm => gtm.WithConsentGrants(GtmConsentSignals.All)) // a grant covers advertising too
```

A plain `UseGtm` now loads the container only once the visitor consents, with every Google Consent Mode
signal `denied` until then: pair it with `CookieConsent` and a policy page. An app whose visitors no
consent rule covers writes `WithoutConsent()`. A grant turns on `analytics_storage` alone; the three
advertising signals are granted only when the app names them with `WithConsentGrants(…)`, so its card asks
for them. `WithConsent()` is gone: consent is the default. Over HTTPS the answer is kept in
`__Host-eq-consent`, so a visitor who answered before the upgrade is asked once more.

### A colour token resolves at a contrast level

```csharp
token.Resolve(ThemeMode.Dark);                          // CS7036 since 0.2.0-preview.69
token.Resolve(ThemeMode.Dark, ContrastLevel.Standard);  // the colour it answered before
```

`ColorToken.Resolve` takes the contrast level beside the mode. Code that resolves a token itself, a
custom realizer, a test or a renderer of its own, passes `ContrastLevel.Standard` for the colour it
painted before, or the level it read from the system. Photon's `PhotonRealizer.Realize` takes the
level after the mode in the same way, and `PhotonHost.Contrast` is set by the shells.

### `MarkdownStyle` is `MarkdownTheme`

```csharp
Style = new MarkdownStyle { BlockGap = 18 }   // CS0246 since 0.2.0-preview.69
Style = new MarkdownTheme { BlockGap = 18 }   // the same style, and now the theme's Markdown slot too
```

A document's style is the record the theme's `Markdown` slot holds, so a theme can style every
document at once. Its members are nullable: one a document leaves null is the theme's, then the
default, so a style that named its members draws as before. `SwipeableRow.ActionWidth` and
`DataTable.RowHeight` are gone with the other constants the navigation and collection components wrote:
they are `ListTheme.SwipeActionWidth` and `TableTheme.DataRowHeight`, and code that read them reads its
theme's (`PhotonTheme.Instance.List!.SwipeActionWidth`).

### A prefetch reads the request's route from its services

```csharp
RouteValues.Current.Param("slug")                          // before, in a prefetch
services.GetRequiredService<RouteValues>().Param("slug")   // now
```

The route is no longer an ambient channel. A component reads it from its context as before
(`context.Route`), which answers the route its tree is drawn for; a prefetch is handed the request's
services and resolves `RouteValues` from them. `RouteValues.Current` and `RouteValues.ClearCurrent` are
gone, and so is `InFlow.Current`: a component reads `context.InFlow`. A host of its own that builds a
tree hands the route to `ComponentContext`, `MarkupHost` or `RenderChannels` (`route:`).

### A component navigates through its context

```csharp
Navigator.Go("/orders");                      // before
Navigator.Of(context).Go("/orders");          // now
```

`Navigator.Of(context)` finds the host of the tree the component is in, so two windows in one process
each navigate their own. The static `Navigator.Go` and `Navigator.Handler` are gone: the last host to
start took every request. A handler that keeps the context its `Build` was handed navigates with it.
A visitor of the vocabulary written outside the SDK answers `Visit(InheritedComponent, TState)`.

### A render's channels are handed to it

```csharp
var channels = new RenderChannels(density: Density.Compact);   // one render's sinks, scope, density and link policy
var html = markupHost.Lower(channels);                         // was markupHost.Lower(styles)
using (RenderChannels.BridgeWith(channels))                    // an escape-hatch page drawn by hand
    page.Render();
var css = channels.Styles.Css;                                 // was the StyleSink armed in StyleSink.Ambient
```

Only code that renders pages itself meets this, a host of its own or a test: an app's pages and
components change nothing. `StyleSink.Ambient`, `GradientSink.Ambient`, `FaceSink.Ambient`,
`ComponentExpansionScope.Ambient`, `VisualNodeComponent.AmbientDensity` and `RenderContext.SetLinkPolicy`
are gone, with `RenderContext.LinkPolicy` and `RenderContext.ResolveDestination`. A render now gets them
as one `RenderChannels`, handed to `MarkupHost.Lower`, or armed with `RenderChannels.BridgeWith` around
an escape-hatch page, whose write-once bridges read it there. What `RenderContext.ResolveDestination`
answered, `RenderChannels.ResolveDestination` answers.

### The clipboard is read asynchronously

```csharp
var text = await clipboard.ReadAsync();                     // was clipboard.Read()

public Task<string?> ReadAsync() => Task.FromResult(Read()); // a clipboard of the app's own that answers at once
```

`ITextClipboard.Read()` is now `ReadAsync()`, as Flutter's `Clipboard.getData` is: the web reads the
clipboard only later, in the browser's paste event or through `navigator.clipboard.readText()`, which may
first ask the person's permission. Await it where a page reads the clipboard, and give a clipboard the app
implements itself a `ReadAsync` that answers with `Task.FromResult`. `Write` stays as it was.

### A value held as `object` keeps its type

```csharp
object o = Tone.Warm;   // a box carrying Tone, where it was the string "warm"
object f = 0.1f;        // a box carrying float, where it was the number 0.10000000149011612
```

Not a compile error. TypeScript written by hand that reads a `List<object>`, a `Dictionary<string, object>`
or any value typed `object` meets a box for an enum member and a float: `typeof x` is `'object'`, the
value is `x.value`, and `String(x)` is .NET's text (`Warm`, `0.1`). JSON is unchanged, so what crosses
the wire reads as before. A value that arrives from the server into `object` is the plain value, and an
unboxing cast to an enum refuses a string, as .NET does: unbox it where its type is known, or type the
member as the enum.

### A spreadsheet's edit records the whole selection

```csharp
SheetSelection before = edit.SelectionBefore;   // was a SheetRange
SheetRange active = before.Range;               // the active range, the last of before.Ranges
CellRef cell = before.Active;                   // the active cell, where it was
```

`SheetEdit.SelectionBefore` and `SelectionAfter` are `SheetSelection`s: every range, the active one
last, and the active cell, so an undo and a redo of a step taken over several ranges bring all of them
back. Code that read them as a `SheetRange` reads `.Range`. `SheetController.Fill` takes a
`SheetSelection` as its `selectionBefore`, and nothing else in an app changes.

### A Photon app's theme is chosen with `UseTheme`

```csharp
builder.Configure(photon => photon.Theme = MaterialTheme.FromSeed(seed));   // before
builder.UseTheme(MaterialTheme.FromSeed(seed));                              // now
```

`PhotonOptions.Theme` is gone, and `PhotonApplication.Theme` carries the theme `UseTheme` chose, Photon's
own when the app chooses none. Configuration never reached it, and the binder walked it anyway.

### A tree's error boundary is its own

```csharp
host.Boundary.Contained                        // was ComponentBoundary.Contained, the process's
host.Boundary.Report = (component, error) => …; // was ComponentBoundary.Report = …
var owner = new ComponentBoundary().Owner();    // was ComponentBoundary.Owner()
```

Only code that hosts a tree itself meets this, a host of its own, a tool or a test: an app's pages
and components change nothing, and every Photon window still reports to the app's logger, or stderr
when it has none. `ComponentBoundary` is an instance now, one per tree, and its `Diagnostics`,
`Report`, `Contained`, `ClearContained()`, `Owner()`, `StructuralOwner()`, `BuildAtDepth`,
`BuildContained` and `ExpandContained` are its own. A `PhotonHost` keeps its window's as `Boundary`
(or takes one in its constructor), a `MarkupHost`, a `RenderChannels` and `WebRealizer.Lower` take one, and
`PhotonApplication.ArmBoundary` arms one with the app's report, which
`PhotonApplication.ContainedReport` replaces when it is set before `Run`. A test reads what was
contained from its tester's `Boundary` (`ComponentTester`, `PhotonTester`).
`component.BuildContained(context)` becomes `boundary.BuildContained(component, context)`.

### A query runs when it is walked, and a list changed under its walk throws

```csharp
var big = orders.Where(o => o.Total > 100);   // runs when big is walked, one order at a time, as .NET's does
orders.Add(order);                            // big now reads the added order too
foreach (var o in orders) orders.Remove(o);   // InvalidOperationException in the browser too, as in .NET
```

Not a compile error. In the browser a LINQ operator read its whole source when it was called, and a list
changed inside a `foreach` was walked on, so a loop that added to its list as it went never ended (#685,
#863). Both now answer as .NET does: callbacks run in .NET's order, `Any`, `First` and `Take` stop where they
answer, and a `foreach`, a query or `List.ForEach` over a list changed under it throws .NET's exception. Code
that relied on the old browser behaviour already threw when the same C# ran in .NET, so its fix is the one
.NET asks for: walk a copy (`orders.ToList()`) or collect the changes and apply them after the loop.

### Four signatures widen, and one provisional entry point goes

```csharp
new DataColumn("Name", GridTrack.Flex(), MinWidth: 96)         // MinWidth and MaxWidth are new, 64 and 1024 by default
var (header, track, align, sortable, min, max) = column;      // was four outputs
var (x, y, turn, sx, sy, fx, fy) = transform;                 // Transform2D: TranslateFractionX and Y are new
Adjustable(child, onAdjust, axis: DragAxis.Vertical)          // axis is new, horizontal by default
new MarkupHost(…)                                             // was WebRealizer.LowerFrame(…)
```

A call that names its arguments, or passes them in order, compiles as before: each new parameter is optional
and keeps today's behaviour. What fails is a positional deconstruction of a `DataColumn` (#1601, a column's
resize bounds) or a `Transform2D` (#1391, a translation by a fraction of the box), which now takes every
output. `WebRealizer.LowerFrame`, the web's provisional frame lowering, is gone: a host that lowered a frame
itself builds it through `MarkupHost` (`Build`, `Lower`, `EndFrame`), which also writes hydration's
unmeasured mark (#1450). An app's pages and components meet none of this.

---

## To 0.2.0-preview.68

**What got simpler.** This release carries two security fixes, and every app on an earlier preview
should take it: the server's HTML shell writes each value it inserts once
([GHSA-222h-8rr5-gfrx](https://github.com/eQuantic/equantic-ui/security/advisories/GHSA-222h-8rr5-gfrx)),
and a Server Action is authorized by the rule its page is
([GHSA-f5p8-xvhw-4j43](https://github.com/eQuantic/equantic-ui/security/advisories/GHSA-f5p8-xvhw-4j43)).
An app declares its icon once and the SDK writes every favicon, the tab's `favicon.ico` included; a
component is tested without a browser through `eQuantic.UI.Testing`; and a string search that would
answer one way on the server and another in the browser no longer builds in silence.

### A string search says its comparison

```csharp
name.StartsWith("ab");                             // EQ1004 in code that reaches the browser
name.StartsWith("ab", StringComparison.Ordinal);   // what the browser always ran
```

`StartsWith`, `EndsWith`, `IndexOf` and `LastIndexOf` of a string, with no `StringComparison`, search by
the current culture in .NET, and the browser has no such search: they ran ordinally there, so
`"\u00ADab".StartsWith("ab")` answered true on the server and false in the browser. Pass
`StringComparison.Ordinal` or `OrdinalIgnoreCase`, which is what .NET's own CA1310 asks of a library. A
method group of one of them fails the same way. A char's search and `Contains` are ordinal in .NET and
stay as they are, and code that stays on the server is not touched.

### An app's icon is told what it is drawn for

```csharp
public VisualNode Build(ComponentContext context, AppIconUse use) =>
    Drawing(use == AppIconUse.Small ? Vectors.Mark : Vectors.Launcher, SizeValue.Fill, label: "Acme");
```

`IAppIcon.Build` takes the `AppIconUse` it is drawn for: `Launcher`, for the home screen and the stores,
and `Small`, for the browser's tab, drawn on a transparent backdrop. An icon with one artwork ignores
the argument. The web build now writes `favicon.ico` (16, 32 and 48) beside the touch icon and the
manifest, the server answers `/favicon.ico` from it, and every page links it: an app that wrote its
favicon link with `AddHeadTag` drops that line. An app's own `wwwroot/favicon.ico` still wins.

### A pressed fill is the box's own `Pressed` diff

```csharp
Pressable(box, onPressed, pressedBackground: theme.Surface);   // before
Pressable(box, onPressed);   // now, where box's BoxStyle says Pressed = new StyleDiff { Background = theme.Surface }
```

`Pressable.PressedBackground` and the factory's `pressedBackground:` are gone: a pressed fill is said
once, on the box the control draws, as its style's `Pressed` diff, and `PressedBackground = x` moves the
same way. A control's press and focus now stop at a control nested in it, on both targets: pressing a
row no longer fills the buttons inside it, and on the web a pressed button no longer presses its row.

### An element tree's owner is made by the boundary that builds its components

```csharp
var owner = new BuildOwner();                    // no longer compiles
var owner = ComponentBoundary.Owner();           // a live owner, as a host or a test keeps one
var once  = ComponentBoundary.StructuralOwner(); // was BuildOwner.Structural()
```

The element engine now runs in the browser too, so it is handed how a component builds instead of naming
the server's boundary: `BuildOwner` takes that delegate, and `ComponentBoundary.Owner()` and
`ComponentBoundary.StructuralOwner()` hand back an owner already wired to it. Only code that drives an
element tree by hand meets this, a custom host or a test. A component test written with
`eQuantic.UI.Testing` creates its owner itself and changes nothing.

### A head tag is an `HtmlTag`

```csharp
shell.AddHeadTag("<meta name=\"theme-color\" content=\"#3b82f6\">");   // no longer compiles
shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));             // the same element, as data
shell.AddHeadTag(new HtmlTag("meta").Attr("name", "robots").Attr("content", "noindex"));   // any element
```

Every script and style the shell writes now carries the request's nonce, so a Content-Security-Policy
can admit the SDK's own elements and nothing else, and markup handed to the shell as text is markup it
cannot stamp: `AddHeadTag(string)` is gone, and `HtmlShellOptions.HeadTags` is a list of `HtmlTag`. A
favicon needs no head tag at all: declare the app's icon once, as an `IAppIcon`, and the SDK writes every
favicon link (#1240). An `IAsset` of your own renders with `Render(string? nonce)`, and writes the nonce
on a script or a style.

### A link writes an href only for a scheme it may carry

A `Link`, a `TextRun` and a Markdown link now write their destination only when it has no scheme (a path,
a query, a fragment, a protocol-relative address) or its scheme is `http`, `https`, `mailto` or `tel`.
Any other, `javascript:` and `data:` among them, writes the anchor with no `href`, on the server and in
the browser alike, and the scheme is read as a browser's URL parser reads it, case and ignored characters
folded away. For whoever called the web realizer's helper: `RenderContext.ResolveDestination` answers
`string?`, null for a destination no href carries, where it answered the destination unchanged.

### A Server Action is authorized as its page is, and called by its full name

```csharp
[Microsoft.AspNetCore.Authorization.Authorize(Roles = "Admin")]   // now guards the actions too
public sealed class OrdersPage : StatefulComponent { [ServerAction] public Task Export() … }
```

An action is decided by the rule a page is: ASP.NET Core's `[Authorize]` and `[AllowAnonymous]` count
beside the SDK's, the policy's schemes are authenticated, and an action that names no requirement is
under the app's `FallbackPolicy`. An app that sets one now protects every action it does not open with
`[AllowAnonymous]`: mark the actions a signed-out visitor calls (a sign-in, a passkey ceremony). A
component drawn inside a protected page carries the page's `[Authorize]` itself. A refusal answers
only "Access denied.", and the roles it failed stay in the server's log.

On the wire, an action's id is its component's full name (`MyApp.Pages.Orders/Export`, it was
`Orders/Export`) and the body must be JSON. An app rebuilt on this SDK meets neither, since the
compiler and the server move together; a caller written by hand (a test, a script, a route matched in an
end-to-end test) names the full id and sends `Content-Type: application/json`. Two actions under one id
now stop the app at start, naming both: give one its own `[ServerAction(Name = "...")]`.

For whoever replaced the authorization service: `ServerActionAuthorizationService` takes only its
logger, and `ServerActionAuthorizationResult.PolicyFailed` and `RolesFailed` are gone (`Forbidden(reason)`
stands for both). An action's file is a parameter of its own: an `UploadedFile` inside another value is
refused.

### An optimized image's quality is one of a set, and its cache has a cap

`ImageOptimizationOptions.Qualities` (`50, 75, 90, 100`) are the qualities the optimizer encodes at: a
request's `q` is rounded to the nearest, and `DefaultQuality` must be one of them, or the app stops at
start. An app that set `DefaultQuality = 80` adds it: `opts.Qualities = [50, 80, 100]`. The cache keeps one
copy per file whatever the url's spelling, and at most `MaxCacheSize` (512 MiB) on disk, the oldest going
first. Copies cached before are made again once. For whoever calls `ImageCache` itself: the first
parameter of `GetAsync`, `GetOrCreateAsync` and `SetAsync` is `source`, not `url`, so a named argument
`url:` becomes `source:`.

### An upload's type is the server's, and the uploads a server keeps are bounded

`UploadedFile.MimeType` is the type the file's extension names, as ASP.NET Core's static files read it
(`application/octet-stream` for one it does not know), where it was what the device sent: an app that
branched on the device's word reads the server's now. `Name` loses control characters and the
characters a file system refuses, and a name Windows keeps for a device gains a leading `_`.

The uploads a server keeps are bounded, a finished one counted until it expires: 100 and 1 GiB per person,
10,000 and 10 GiB for the whole store, read from `EQuantic:Uploads` (`MaxUploadsPerOwner`,
`MaxBytesPerOwner`, `MaxTotalUploads`, `MaxTotalBytes`). An app that receives more raises them there. A
`Folder` under the web root now stops the app at start: move it outside. So does a policy that accepts
files larger than a byte limit, which would refuse every upload: raise the limit, or lower the policy.

---

## To 0.2.0-preview.67

**What got simpler.** A `WebFrame` hands the embedded document what its page may use, by name:
`WebSandbox.Payment`, `Camera`, `Microphone`, `Location`, `Fullscreen`, `CopyToClipboard` and
`Passkeys`, so a payment provider's checkout embedded in a page offers Apple Pay and Google Pay, with
no iframe written by hand ([Components](LayoutLinksAndOverlays#an-embedded-page-webframe)). And an app in European
Portuguese reads the SDK's components in Portuguese: `pt-PT`, `pt-AO`, `pt-MZ` and every Portuguese
culture but Brazil's fall back to the new `pt` catalog, where they read English
([Localization](Localization)).

**Nothing breaks.** No API moved or was removed: seven members were appended to `WebSandbox`.

### What reads differently

Not a compile error, and nothing to change unless a page counted on the English:

- An app whose culture is Portuguese but not Brazil's reads the SDK's built-in texts in European
  Portuguese: "Escolher ficheiros" where it read "Choose files". Its output carries one more satellite
  folder, `pt/`, which `<SatelliteResourceLanguages>` drops like the others.

---

## To 0.2.0-preview.66

**What got simpler.** A page takes files with no JavaScript: `FileUpload` lets a person choose or drop
them, sends them in parts that survive a dropped connection, and a Server Action receives each as an
`UploadedFile` it reads as a stream, under an `UploadPolicy` the page and the server both read
([Uploads](Uploads)). A theme ships its faces, in any of the nine weights, and a Google Fonts face is
fetched by the build and served by the app ([Design System](DesignSystem)). The spreadsheet scrolls
both axes, selects as Excel does, edits a cell with every character a keyboard types and is read
aloud as a grid. The code editor folds, goes to a definition, its references, a line or a symbol,
inserts snippets, edits at every caret and moves, copies, joins and sorts lines
([Code Editor](CodeEditor)). A drawing's shapes are inputs.

### `Spreadsheet` is a family of its own

```csharp
using eQuantic.UI.Spreadsheets;           // where a page names the type
Spreadsheet(controller)                   // the factory needs no using
CellRef.ColumnName(col)                   // was Spreadsheet.ColumnName(col)
```

The spreadsheet left `eQuantic.UI.Components` for `eQuantic.UI.Spreadsheets`, which both SDKs add
themselves, as they add the charts. Its sizing constants (`HeaderHeight`, `MinColWidth`…) left with it.

### A face is a `FontFamily`, not a name

```csharp
new TypeStyle(16, 24, FontWeight.Regular, 0, 1.3f, Family: new FontFamily("Inter"));  // was Family: "Inter"
public FontFamily? MonoFamily => new("JetBrains Mono");    // an IAppTheme of your own; was string?
style.WithThemeFace(theme)                                 // was WithCodeFace
```

`TypeStyle.Family` and `IAppTheme.MonoFamily` carry the family and its files, so every target loads
the same face.

### The document is the theme's

`HtmlShellOptions.SetBaseStyles` and `BaseStyles` are gone: they replaced the SDK's stylesheet, and the
document is now written from the theme. `AddStyles` still appends CSS of your own, for what a theme
cannot say yet. `PhotonCssGenerator` is `ThemeStylesheet`.

### `CodeBlock` and the code editor's engine

```csharp
new CodeBlock(code, "csharp") { ActiveLines = [line] }   // was ActiveLine = line
controller.Changed = change => Use(change.Edits);  // was Action<CodeEdit?>
public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation)
                                                    // an ICodeFoldProvider of your own; was FoldsFor(document)
```

The editor holds a caret per selection, so a change is a list of edits, `CodeHistory.Undo` and `Redo`
answer every selection, and `CodeHistory.Record` takes a `CodeStep`. `CodeBlock.MinHeight` and `SelectionAlpha` are
gone: a bounded editor fills its viewport by layout. `CodeGrid` gained `Measure`, so a positional
deconstruction of it takes one more member.

### The spreadsheet's engine

```csharp
sheet.HandleKey(key, modifiers, KeyboardConvention.Standard, clipboard);   // the convention is new
sheet.HandlePointer(phase, position, modifiers, clicks, PointerKind.Mouse); // the kind is new
sheet.BeginEdit(seed, SheetEditMode.Enter);                                // the mode is new
sheet.SelectRows(anchor, focus, add: false);                               // was SelectRows(from, to)
```

A model of your own implementing `ISheetSurfaceModel` adds the same two parameters. The cell's editor
is a real text field now, so `SheetController.Draft`, `TypeIntoDraft`, `EraseFromDraft` and
`SheetKeymap.Type` are gone. `SheetGrid` is `(Scroll, HeaderWidth, HeaderHeight)`.

### Source compiles unchanged, an assembly built against the old signatures is rebuilt

`UI.TableView`, `UI.TableViewport` and `UI.TableViewCell` gained optional last parameters (a cell's
`role`), and `SemanticNode` gained `Place` and `Extent`, so a positional deconstruction of it takes two
more members.

### For whoever hosts the compiler or Photon

`SourceMapComposer.Compose` takes three more optional parameters, `PatternConverter.BuildCondition` and
`CollectBindings` lost their type argument, `LookupIndexerStrategy` is gone and `IndexFromEndStrategy`
answers on the IR: the compiler is a tool, and its surface is never promised. `PhotonHost.PointerMove`
takes the keys held, `PhotonHost.Focus` an id and `PhotonRealizer.Realize` the hovered part, each as an
optional last parameter. The native track is experimental, and an app built with
`eQuantic.UI.Sdk.Native` names none of this.

### New settings

`EQuantic:Uploads` in appsettings (`Folder`, `MaxUnfinished`, `Expiry`), and `EQuanticFontsFile` and
`EQuanticFontsNamespace` in the csproj: where the build writes the catalog of the faces it fetched,
and in which namespace. Each has a default, and nothing an app set stops being read.

## To 0.2.0-preview.65

**What got simpler.** A passkey takes no JavaScript: a page creates one and signs in with it through
`IPasskeys`, relaying the relying party's Web Authentication JSON
([Capabilities](Capabilities#passkeys)). A table scrolls a grid larger than any screen on both axes,
with pinned rows and columns ([Table View](TableView)). And the code editor shows the problems in
its code and explains what the pointer rests on ([Code Editor](CodeEditor)).

### `CellRef.Key` is a `long`

```csharp
long key = cell.Key;                  // was an int
var same = CellRef.FromKey(key);      // takes a long
```

Excel's last cell, `XFD1048576`, has one key on both targets, and `SheetDocument.Cells` is keyed by
`long` too.

### `Task.Delay` answers as .NET does

Not a compile error. In the browser, `Task.Delay` waits for a `TimeSpan` as for milliseconds, is
cancelled by its token, and refuses what .NET refuses, with .NET's message. A code editor's undo and
redo raise the edit they made, where they raised null.

### For whoever hosts Photon

`PointerKind` moved to `eQuantic.UI.Primitives` and gained `Stylus`. `PhotonHost.ScrollBy` takes both
axes of the wheel and whether it stepped, and `PressDown` takes the pointer's kind. `RealizeResult`
and `FocusStop` carry the table, `CodeRegion` the code's notes and `PhotonRealizer.Realize` a
development log, each as an optional last parameter: source compiles unchanged, an assembly built
against the old signatures is rebuilt, and a positional deconstruction of a `CodeRegion` or a
`FocusStop` takes one more member. The native track is experimental, and an app built with
`eQuantic.UI.Sdk.Native` names none of this.

## To 0.2.0-preview.64

**What got simpler.** Photon builds what changed: a frame after a press builds the components whose
handlers called `SetState`, and a press on one card of a dashboard went from 94,190 to 31,246 bytes
a frame. A Server Action that reads a file builds, since the client boundary reads only the code
that crosses to the browser. A phone opens a link, `tel`, `sms`, `mailto`, `geo` and `https`,
through `IUrlLauncher`. A method group of a .NET member is the delegate its call is,
`items.Select(DateTime.Parse)` included. And an e-mail says which language it is in
([Email Realizer](EmailRealizer)).

### `using eQuantic.UI.Sheet;`: the spreadsheet's engine has an assembly of its own

```csharp
using eQuantic.UI.Sheet;            // SheetController, its document, its keymap

sheet.CopyText();                   // was CopyTsv()
sheet.Paste(text);                  // was PasteTsv(text)
var first = sheet.Grid.FirstRow;    // was the surface's FirstRow
```

`SheetController` and the rest of the engine left `eQuantic.UI.Primitives`, and both SDKs add the
assembly to an app. A hand-built `SheetSurface` takes the engine as its `ISheetSurfaceModel`, which
`SheetController` is.

### `IWorkspace.OpenUrl` is `IUrlLauncher.OpenUrlAsync`

```csharp
await launcher.OpenUrlAsync(new Uri("https://equantic.tech"));   // IUrlLauncher, injected
```

`IWorkspace` keeps the doors for a file, `Reveal` and `OpenFile`, and every Photon shell registers
`IUrlLauncher`.

### `NotifyMounted`, `NotifyUnmounted`, `StateInvalidated` and `ComponentInstanceStore` are gone

A host keeps its tree in elements, and a `SetState` marks its element. Code that changed a
component's state outside `SetState` calls it, or the host's `Invalidate()` for a model outside the
tree. A `SemanticNode` names its node by `Id`, an integer, where it named a `Path`.

### `EQ2004` and `EQ2010` where the browser had no answer

```csharp
var name = CultureInfo.CurrentCulture.Name;   // EQ2004: a .NET read nothing carries
var label = Status.Label;                     // EQ2004: a package's static
var type = value.GetType().Name;              // EQ2004
var key = Vault.Key();                        // EQ2010: the app's own [ServerOnly] type
```

Each built before and threw in the browser. Call it in a `[ServerAction]` and hand the browser what
it answers. [Diagnostics](Diagnostics) lists every form.

### For whoever hosts the compiler

`UserDefinedOperators`' `Binary`, `Unary` and `Conversion` take `JsExpr` operands and whether C#
lifts the call, `StructuralEqualsStrategy.Convert` is `ConvertIr`, `RuntimeProvidedTypeScanner.Collect`
takes `asComponent`, and `SemanticValidator` is gone. `EmailRenderer.Render` gained an optional
culture, so an assembly built against the old signature is rebuilt.

### The browser answers as .NET does

```csharp
object.Equals(a, b);                     // a's own Equals, where it was a ReferenceError
var text = $"{(1, 2)}";                  // (1, 2), where it was 1,2
var sum = decimal.MaxValue + decimal.MaxValue;   // OverflowException, where it printed a number
var same = left == right;                // two nullable record structs, compared by value
```

Not a compile error. `Equals` and `ToString` through null throw `NullReferenceException`, an enum's
`Equals` and `GetHashCode` read its value, a LINQ join, `Distinct` and `GroupBy` compare a tuple, a
record or an anonymous key by value, a sorted dictionary's `Keys` are a live view, a span scaled by
`2.5` rounds to the even tick, and a struct's own operator over a null answers as C#'s lift does.

## To 0.2.0-preview.63

**What got simpler.** A link opens the app on a phone from the line that already did it on a Mac:
`builder.Bundle.UrlScheme("acme")` writes the URL type an iPhone reads and the link filter Android
matches, and `IDeepLinks` answers on both phones ([Capabilities](Capabilities#a-link-into-the-app)).
What an iPhone app declares in C# reaches its `Info.plist`, the usage descriptions included. A
library's code reads the projects it references, a constant included, which 0.2.0-preview.62 refused
with `EQ2006` ([Build Flow](BuildFlow#a-class-library-shared-by-a-solutions-projects)). A class named
as .NET names one of its types, a `Type` or a `Math` of your own, is a module the page imports. A
queue and a stack are drained with `TryDequeue` and `TryPop`. And every package's readme shows the
samples running.

### `EQ2004`: a member of a queue, a stack, a linked list or a sorted set the runtime does not carry

```csharp
var slice = scores.GetViewBetween(10, 20);      // EQ2004
```

A member of `Queue<T>`, `Stack<T>`, `LinkedList<T>`, `LinkedListNode<T>` or `SortedSet<T>` that the
runtime does not carry stops the build, naming the member. It built before, went out under its
camel-cased name and was a `TypeError` in the browser. What the runtime carries of the five grew in
this release, and a sorted set's views are
[#865](https://github.com/eQuantic/equantic-ui/issues/865).

### On Android, an app that declares a scheme is a single task

Not a compile error. A link opened while the app runs reaches the running app, where the system
could start a second copy over it, and only a link on a scheme the app declared is delivered,
whoever sent it.

### For whoever hosts the compiler

`QueueStackStrategy` writes the IR: its `Convert`, which answered text, is `ConvertIr`, which answers
a `JsExpr`. An `AppBuild` that is handed referenced projects is handed the app's
`project.assets.json` too, in `AppBuildOptions.ProjectAssetsFile` (`--project-assets` on eqc's
command line), and stops with `EQ0001` without it. The SDK hands the file itself.

### The browser answers as .NET does

```csharp
list.Remove(node);                       // removes that node, where it removed nothing
var node = new LinkedListNode<int>(1);   // a node, where it was a linked list
items.ForEach(queue.Enqueue);            // enqueues, where the call lost the queue
```

Not a compile error. A linked list links by its nodes: a node belongs to one list at a time and a
removed node to none, and a null, a foreign or an attached node is refused as .NET refuses it.
`TryDequeue`, `TryPop` and `TryPeek` write the element, or the type's default, into their `out`
argument. A sorted set answers `TryGetValue`, a queue and a stack keep .NET's capacity, and a linked
list answers `Find`, `FindLast`, `AddAfter`, `AddBefore` and `CopyTo`. Each compiled and was a
`TypeError` in the browser.

## To 0.2.0-preview.62

**What got simpler.** A class library shared by a solution's projects is a `ProjectReference` and
nothing else: what a page uses of it reaches the browser, a static class, a record, a component and
its strings ([Build Flow](BuildFlow#a-class-library-shared-by-a-solutions-projects)). A field on a
phone opens the platform's keyboard with no code of yours, and the screen makes room for it
([Photon](Photon#the-phones-keyboard)). `ICamera` answers on Android as it does on iOS, through the
`UseCamera(reason)` and the `CameraPreview` an app already wrote
([Capabilities](Capabilities#the-camera-on-a-phone)). An Android app keeps its screen when it comes
back, turns without crashing, and closes what is open on back. An iOS app launches when it is built
with the iOS 27 SDK, with no delegate and no plist key of yours. An app builds whatever its folders,
its assembly name and its title hold, a `$`, a backtick or a quote included, and every `BunPackage`
it declares is installed. And more of the C# a page runs in the browser answers what .NET answers: a
date and a time span read and written in the page's culture, a text's case, `Split`, LINQ's
overloads, `Convert`'s encodings, and a queue, a stack and a sorted set.

### `EQ2010`: a component calls its own `[ServerOnly]` member

```csharp
[ServerOnly]
private string Secret() => _vault.Read();

public override VisualNode Build(ComponentContext context) =>
    Text(Secret());                          // EQ2010
```

A member marked `[ServerOnly]` is refused in the code of its own type too. It built before, and the
page's module called a member its twin does not have. Call it from a `[ServerAction]`, whose body
does not cross.

### A culture a call names is the page's or the invariant one

```csharp
DateTime.Parse(text, new CultureInfo("pt-BR"));     // EQ2108
name.ToUpper(new CultureInfo("tr-TR"));             // EQ2108

DateTime.Parse(text);                               // the page's culture
DateTime.Parse(text, CultureInfo.InvariantCulture);
```

A culture handed to `Parse` or `TryParse` of a date, a time or a time span, or to `ToUpper` or
`ToLower`, crosses as `CultureInfo.CurrentCulture`, a null one or `CultureInfo.InvariantCulture`.
Each built before: the reader failed the page, and the casing dropped the culture it was handed. The
page's culture is the one the server installed, so a tr-TR page upper-cases `i` to `İ` with no
culture named.

### A date is read in the page's culture

```csharp
DateTime.Parse("01/02/2024");                                 // the 1st of February on a pt-BR page
DateTime.Parse("01/02/2024", CultureInfo.InvariantCulture);   // the 2nd of January on every page
```

Not a compile error. `Parse` and `TryParse` of the five time types read the invariant shapes whatever
the page was, so a value written with `ToString()` did not read back. Name
`CultureInfo.InvariantCulture` where a text is in the invariant form whatever the page: a value from
an API, a query string, a file.

### A record of a referenced project crosses whole

A record of another project that a Server Action answers has a twin now, the whole record, as an
app's own record has. A method of it that a browser cannot run fails the build at that method,
though no page calls it. Keep that method out of the type the page reads: an extension method in a
class of its own is called the same way
([#826](https://github.com/eQuantic/equantic-ui/issues/826)).

### More that stops the build

Forms that compiled and then answered wrongly in the browser, or failed there, stop the build now:

- `EQ1004`: a `DateOnly` constructor that takes a `Calendar`, as a `DateTime`'s already was, a
  reader's styles other than white space, a span handed to `Parse` or `TryParse`, and one handed to
  `Convert.ToBase64String` or `Convert.ToHexString` that is not a collection expression.
- `EQ2004`: `ParseExact`, `TryParseExact` and `GetDateTimeFormats`, which built and failed the page.

### For whoever hosts the compiler or writes against a shell

An app that writes pages meets none of these.

- `ModuleBundler.Bundle` takes the folder bun runs in, after the path of bun.
- `Eq.SplitOnWhiteSpace` is gone: a `Split` is `Eq.StringSplit` or `Eq.StringSplitAny`.
- `PhotonRealizer.Realize` takes `composing` after `markedText`, so a call that passes `pathCache` or
  a later argument by position names it now.
- An `ObjCBlock` is built over a static `[UnmanagedCallersOnly]` entry point and a context, read
  back with `ObjCBlock.Context<T>(block)`, where it took a delegate.
- On iOS the window is `PhotonSceneDelegate`'s, and `PhotonAppDelegate` no longer holds it.

### The browser answers as .NET does

Not compile errors. A page that relied on the old answer gets .NET's now:

- `TimeOnly.Parse("9:30 PM")` is 21:30, where it was half past nine in the morning, and
  `TryParse(text, out value)` of the five time types answers true or false.
- A `TimeSpan` writes the format it is given (`ToString(@"hh\:mm")` is `01:02`, where every format
  wrote `01:02:00`) and is read as .NET reads one: `10` is ten days, `24:00:00` twenty-four, and
  `00:60:00` throws.
- `ToUpper` and `ToLower` change each code unit to exactly one other: `ß` stays `ß`, where the
  browser wrote `SS`.
- `Split` answers as the overload C# binds: an array of separators splits at any of them, an empty
  separator splits nothing, and the count and the options apply. `LastIndexOf` of a string reads its
  start as the last char a match may cover.
- `FirstOrDefault`, `LastOrDefault` and `SingleOrDefault` handed a default value answer it, where it
  was called as a predicate. `Zip(second, third)` answers triples, `Average` computes in the
  element's type, and `SequenceEqual` handed a comparer compares.
- A `foreach` over a queue, a stack, a linked list or a sorted set that changes under it ends with
  .NET's `InvalidOperationException`, where `foreach (var x in set) set.Add(x + 10);` never ended.
  Their `CopyTo` and a sorted set's set operations answer, where each was a `TypeError`, and a null
  source handed to a collection's constructor throws .NET's `ArgumentNullException`.
- `Convert.ToBase64String` and `ToHexString` write .NET's encoding, where each wrote `1,2,255`.
- An interpolation hole's alignment pads: `{name,Widths.Name}` named a member the twin does not have.
- On Android, back closes an open dialog, sheet, drawer or menu before it leaves the app.

## To 0.2.0-preview.61

**What got simpler.** A component hears the server: it subscribes to a typed topic, any code on the
server publishes to the same `ServerTopic<T>`, and the payload arrives as the C# type it was, over
one connection per page ([Server events](ServerEvents)). A page requires its authorization with the
`[Authorize]` a Server Action takes, and a Server Action refuses a request another site's page
sends. A layout follows the box it lands in: a `Drawing` fills its column with `SizeValue.Fill`, a
`Positioned` child is placed by fractions of its stack and shifted by fractions of itself, and
`GridTrack.AutoFill(min)` repeats a track as often as fits. Type follows the window
(`TypeStyle.WithFluidSize`), a control shows its press and its focus on every target
(`BoxStyle.Pressed`), and a target under a pointer keeps a 24dp floor. The code editor completes as
a word is typed. An edit under `dotnet watch` reaches the browser, and the page keeps its state. A
number and a date print in the page's culture, from the format data .NET itself holds. And more of
the C# a page runs in the browser answers what .NET answers: a class, a record and a struct are
built and copied as C# builds and copies them, a nested class and an exception class of the app's
cross, and a list, a set, an indexer and a null argument answer as .NET's.

### `Drawing.Width` is a `SizeValue`

```csharp
float w = drawing.Width;          // no longer compiles
float w = drawing.Width.Value;    // the dp width; check Width.Kind for a fill
```

A drawing's width can be a fill now. `drawing.Height` is the height you gave, 0 when the artwork's
aspect decides it, and `drawing.HeightAt(width)` answers the height at a width. Construction is
unchanged: `new Drawing(art, 240)` converts.

### A filling child placed on one side fills to the other, on Photon too

A `Positioned` child that fills an axis and is anchored on one side of a stack whose size is known
now fills from that edge to the opposite one on Photon, as the web always drew it (`left: 100px;
right: 0`): in a 400dp stack, `Start = 100` with a `SizeValue.Fill` box gives a box 300 wide at x 100,
where Photon used to lay it out 400 wide and let it overhang. Nothing to change unless a native
layout relied on the overhang.

### `ServerActionHub` is gone

```csharp
public sealed class Notifier(IHubContext<ServerActionHub> hub)     // no longer compiles
public sealed class Notifier(IServerEventPublisher events)
```

The hub, its route `/_equantic/hub` and the `AddSignalR()` call `AddUI` made are gone. What the hub
was reached for is a capability now: declare a `ServerTopic<T>`, say who may hear it in
`UseServerEvents`, and publish with `await events.PublishAsync(topic, payload)`
([Server events](ServerEvents)). An app that maps SignalR hubs of its own calls
`builder.Services.AddSignalR()` itself.

### A Server Action refuses a request from another origin

Not a compile error: a `403 Forbidden` where the action used to run. A page served from another
domain than its actions lists that origin, in `Program.cs` or under
`EQuantic:ServerActions:AllowedOrigins` in `appsettings.json`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

The app's own host is the request's `Host`, so an app behind a proxy that rewrites it calls
`app.UseForwardedHeaders()` with the proxies it trusts, or lists its public origin. A proxy that
only ends TLS needs no setting, since the scheme is not compared. A request with neither an
`Origin` nor a `Sec-Fetch-Site` header is not a browser's, and runs as before
([Security](Security)).

### A class-level `[Authorize]` guards the page too

```csharp
[Page("/orders")]
[Authorize]                 // guarded the page's Server Actions, and guards the page now too
public sealed class OrdersPage : StatefulComponent { … }
```

An anonymous visitor is challenged by the app's default scheme where the page used to render, and a
signed-in one without the policy gets 403. A page that stays public while its actions are guarded
carries the attribute on each action instead ([Security](Security)).

### `EQ1009`: two constructors that take the same number of arguments

```csharp
public sealed class Coded
{
    public Coded(int code) { … }
    public Coded(string text) { … }       // EQ1009
}
```

A JavaScript class has one constructor, so a twin takes a branch per C# constructor on how many
arguments arrived, and two that take one count cannot be told apart. Until now the twin kept one
constructor, and a `new` that meant another ran it. Give one a count of arguments of its own, or
say it with a static factory: `static Coded FromText(string text) => new(text.Length)`. It holds
for every class, record and struct that reaches the browser. A record's copy constructor is not
counted, nor is the `(SerializationInfo, StreamingContext)` one Visual Studio's exception template
writes.

### More that stops the build

Forms that compiled and then answered wrongly in the browser, or failed there, stop the build now:

- `EQ2014`: an exception built or tested where a type argument it carries is a type parameter
  (`new Failed<T>()` in a generic method, `catch (Failed<T>)`, an exception class declared inside a
  generic class). Build and test it where its type arguments are concrete.
- `EQ2010`: an extension method of a `[ServerOnly]` class called on a value that crosses
  (`curve.Ease(t)` is `CurveEvaluator.Ease(curve, t)`), and a type declared inside a `[ServerOnly]`
  class or an attribute, however the page names it.
- `EQ2007`: a comparer that changes equality handed to `ToDictionary`, `ToLookup`, `GroupBy` or
  `Distinct`. Drop it, or normalize the keys on the way in. One that asks for the default passes.
- `EQ2004`: a `System.Range` kept in a variable or handed to an indexer that takes the `Range`
  itself, a method group over a .NET extension (`list.Any`), and a .NET collection's own
  `GetEnumerator()` returned from yours (yield the items instead).
- `EQ1007`: a second indexer in a type, a member on `Item` or `SetItem` beside one, and a type that
  implements `IEnumerable<T>` over two types.
- An exception class of the app's is transpiled like any class, so a typed `catch` finds it and its
  members answer in the browser. One whose members reach what the browser cannot run fails the
  build with that member's own diagnostic: mark the class `[ServerOnly]`.

And forms that failed the build pass it now: a dictionary built with `StringComparer.Ordinal` (the
regression of `.60`), a call, an element or a property in front of `?.`, a .NET member reached bare
through `using static` where its qualified spelling translates, and a number written as text with
no culture named (`EQ2110` is about reading one now, and `EQ2109` is retired).

### A completion provider takes a context and answers a list

```csharp
Task<IReadOnlyList<CodeCompletionItem>> CompleteAsync(
    CodeDocument document, CodePosition position, CancellationToken cancellation)   // no longer compiles

Task<CodeCompletionList> CompleteAsync(
    CodeDocument document, CodePosition position, CodeCompletionContext context, CancellationToken cancellation)
```

Wrap the items: `new CodeCompletionList(items)`. The context says what asked (`Trigger`, and the
`Character` that opened the list) and in which `Language`, and a list marked `IsIncomplete` is
asked again whenever the word changes. A language derived from `CurlyBraceLanguage` renames its
`Keywords` override to `ReservedWords`: `Keywords` is public now, the reserved words, the built-in
types and the constants in one list, which a completion offers ([Code editor](CodeEditor)).

### The image optimizer takes the formats it encodes

```csharp
options.UseImageOptimization(images => images.Formats = ["image/avif", "image/webp"]);   // stops the app at startup
options.UseImageOptimization(images => images.Formats = ["image/webp"]);
```

`Formats` takes `image/webp`, `image/png` and `image/jpeg`, the formats an encoder here writes.
AVIF never was one: listed first, it was negotiated with every browser that takes it and answered
with JPEG. The optimizer runs on SkiaSharp now, its natives in the package: a `.tiff` source is
refused, an animated GIF or WebP is served as it is, and a source past `MaxSourceSize` is refused
whoever hands it over. `new ImageOptimizer()` and `new BlurPlaceholderGenerator()` take the
`ImageOptimizationOptions`: resolve both from the services, where `UseImageOptimization` registers
them ([Image](Image)).

### A Photon hit region says where its control is drawn

```csharp
var (bounds, node, path) = hit;             // no longer compiles
var (bounds, drawn, node, path) = hit;
```

For a test that reads what `PhotonRealizer.Realize` hands back. `HitRegion` gains `Drawn`, the
control's own box without the slop that grows its target, after `Bounds`, in its constructor too.
`TextRegion`, `SheetRegion` and `CodeRegion` gain members at the end (`Visible`, and `Offered` on a
code region), so a positional deconstruction of one names them, and construction compiles as before.

### A flex weight is refused where it is written

```csharp
Spacer(flex: 0)      // throws ArgumentOutOfRangeException: a spacer's weight is 1 or more
Gap(12)              // the rigid gap
```

Not a compile error. A `Flexible` of weight zero takes no share of the leftover and keeps its
basis, or its content's size, where the constructor raised a zero to 1 and the item grew. A
negative weight, basis or shrink throws where it is written, on the server and in the browser.

### What draws differently

Not a compile error, and nothing to change unless a layout leaned on the old drawing:

- On the web a `Text` is a block wherever it sits, with a line box of its own, and takes the width
  its parent gives. As an inline span in a padded pill, a 10/15 label was 26.5px tall where its
  parts add up to 21.
- On Photon a `Text` takes the width its parent decides (a `Box` with a width, a `Row` or a
  `Column` that stretches it), so a centred line is centred across that width, as on the web. A
  label that should hug sits in a `Row`, or names its width.
- `BoxStyle.Focus` is the focus of the control the box is inside, on both targets. On the web it
  matched nothing, since a box is never focusable, and Photon never drew it.
- A pinned header's `ScrolledStyle` applies every member on every target, an `Elevation` included.
- On Photon a press inside a control's own box is that control's, before any neighbour's slop, and
  a transformed box takes the pointer where it is drawn.
- A `Checkbox` or a `Radio` without a label takes a pointer on 24dp, where its target was its own
  20dp box.

### The browser answers as .NET does

Not a compile error. Code that leaned on JavaScript's answer gets .NET's:

- A number and a date print in the culture the page was rendered in, from .NET's own
  `NumberFormatInfo` and `DateTimeFormatInfo`, where `Intl` laid them out by its own tables. A page
  with no culture installed formats in the invariant culture, never in the browser's locale.
- A `DateTime` carries its `Kind`: `Now` is local and the local time is the browser's time zone,
  `DateTimeOffset.Now` carries the browser's offset, a UTC value crosses the wire with its `Z`, and
  a component out of range throws as .NET's constructor does.
- A null-conditional read is `null` where its value is used, never JavaScript's `undefined`.
- A null handed to a LINQ operator's sequence, to `new Guid(text)` or to a token's `Register` is
  caught by `catch (ArgumentNullException e)`, and `e.ParamName` is .NET's. `CompareTo(null)`
  answers 1.
- A list and an array sort by .NET's sort, unstable as .NET's is, `BinarySearch` answers the
  complement of the insertion point for a miss, `IndexOf`, `Contains` and `Remove` compare by the
  element type's equality (a NaN finds a NaN, a record finds its equal), and
  `List<int> copy = new(source)` is a copy, where it was an empty list.
- A `HashSet<T>` is the runtime's class, by the element type's equality, and an element added
  while a `foreach` walks it throws `InvalidOperationException`.
- A char's `IndexOf` and `LastIndexOf` given a start and a count search that range, and one outside
  the string throws `ArgumentOutOfRangeException`.
- `strip[1..3]` over a type of the app's calls `Slice(1, 2)`, as C# does, where it called the
  twin's `slice(1, 3)`.
- A framework exception's `Message` is the text .NET writes, a constructor without a message
  included.
- A record, a struct and a tuple compare each member by its type's default comparer, as .NET does:
  an array or a `List<int>` held in one compares by reference.
- A generic record equals only a value of its own closed type: `new Box<int>(1)` no longer equals
  `new Box<double>(1)`.
- `with` copies a record through its own copy constructor when it declares one, and a mutable
  struct or a value tuple is copied where C# copies it, so a write to one copy no longer shows in
  the other.
- A class's twin runs the constructor the `new` names, with its initializers in declaration order
  and its `: base(…)` arguments, where it kept its widest constructor and called its base's with
  none.
- A method declared with `new` and called through the base type reaches the base's method.
- A dictionary reaches the browser enumerating in the order the server held it (`3, 1` where it
  arrived as `1, 3`). On the SDK's wire it is its `[key, value]` pairs, so a client outside the SDK
  that calls a Server Action by hand reads and sends a dictionary as `[[key, value], …]`.
- A `Queue`, a `Stack`, a `LinkedList` and a `SortedSet` cross as arrays in the order each
  enumerates, so one sent to a Server Action arrives as the collection.
- A page answers `HEAD` as it answers `GET`, where a `HEAD` fell through to the fallback and
  answered 404.
- Hand-written JavaScript that reads a transpiled value meets its C# shape: a class declared inside
  another is a module of its own named `Owner$Inner`, and a `HashSet` is the runtime's set.

---

## To 0.2.0-preview.60

**What got simpler.** A page's server data reaches the browser by itself: a field, an
auto-property and a captured primary-constructor parameter all hydrate, and a service the page only
reads crosses as what it reads, never whole. A hover can move a box and change its shadow, on the
web and on Photon. A route's title reaches the browser's tab, and two pages of one name each serve
their own route. On Photon a screen reader hears a radio, a tab, a menu item, an option and a
navigation destination as what they are, where each was a button. And more of the C# a page runs in
the browser answers what .NET answers: a dictionary's order and its `Add`, LINQ over any sequence, a
string's chars, an enum's text and casts, a `catch` by its type and its filter, `GetHashCode`, a
Guid's text, a date printed through its specifier, a string search by its comparison, and a
constant in its own type. A breakpoint inside a lambda, an initializer or a body with an `out`
parameter binds on its own line.

### `IServerRenderingService` takes the page's `Type`

```csharp
await rendering.RenderPageAsync("HomePage", context);          // no longer compiles
await rendering.RenderPageAsync(typeof(HomePage), context);
```

`PreparePageAsync` and `IsSsrEnabled` change the same way. The server holds a page by its type, so
two pages of one name in two namespaces each answer at their own route.

### `StyleDiff` is a class

```csharp
var background = style.Hover!.Value.Background;   // no longer compiles
var background = style.Hover!.Background;
```

`BoxStyle.Hover`, `BoxStyle.Focus` and `Pinned.ScrolledStyle` were nullable structs and are nullable
references now, so `.HasValue` becomes `is not null`. Building one with `new StyleDiff { … }`
compiles as before.

### `EQ2114`: a service the page's browser code uses in a way the build cannot follow

A page whose browser-side code uses a service the container hands it, in a way the build cannot
follow, fails the build with `EQ2114`, which names the page, the value and the expression: a method
called on it, the value converted to text, compared, enumerated or stored in a collection, a member
a .NET type declares (a list's `Count`), or a read while the page is constructed. Until now the
whole service went into the page's HTML. Decide on the server, in `PrefetchAsync` or a
`[ServerOnly]` member, and keep the result in a field, or call a `[ServerAction]` when the
browser's state is an input.

The null check in a constructor is the common case:

```csharp
_options = options ?? throw new ArgumentNullException(nameof(options));   // EQ2114
_options = options;
```

The browser constructs the page without the value, so the check threw there, and the container
already refuses to build a page without a service it requires.

### A search by a culture comparison fails the build

```csharp
name.Contains(term, StringComparison.CurrentCultureIgnoreCase)   // EQ1004
name.Contains(term, StringComparison.OrdinalIgnoreCase)
```

The same holds for `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf` and `Replace` given a culture
comparison or a `CultureInfo`. The browser has no culture-aware search, and the answer it gave was
the ordinal one. A comparison held in a variable passes the build, and a culture one throws
`NotSupportedException` when the call runs. `Equals` and `string.Compare` by a culture compare
whole strings and keep working.

Two more forms that compiled and broke in the browser now stop the build: a UTF-8 literal
(`"ab"u8`, `EQ1004`), and a .NET member reached bare through `using static` that has no translation
(`EQ2004`). Write the member qualified where that form translates, or keep it on the server.

### A dictionary built with `StringComparer.Ordinal` fails the build

```csharp
Dictionary<string, Job> jobs = new(StringComparer.Ordinal) { ["a"] = a };   // EQ1004 on .60
Dictionary<string, Job> jobs = new() { ["a"] = a };
```

A regression of this release ([#577](https://github.com/eQuantic/equantic-ui/issues/577)), fixed in
the next. A string key compares ordinally by default, in .NET and in the browser, so dropping the
comparer changes nothing. A comparer that changes equality, such as
`StringComparer.OrdinalIgnoreCase`, was refused before and still is, with `EQ2007`.

### The browser answers as .NET does

Not a compile error. Code that leaned on JavaScript's answer gets .NET's:

- `Dictionary.Add` of a key already there throws `ArgumentException`, as it does on the server.
  `d[key] = value` keeps replacing.
- A dictionary enumerates in .NET's order, the order of insertion while nothing is removed
  (`d[3] = 30; d[1] = 10;` lists `3, 1` where it listed `1, 3`), and adding a key while a `foreach`
  walks it throws `InvalidOperationException`.
- An exception's `name` is its .NET type, so the console and a contained component print
  `InvalidOperationException: …` where they printed `Error: …`.
- A string's `foreach` and `ToCharArray` give UTF-16 code units, so an emoji is two chars.
- `o is int` over an `object` holding `2.5` is false.
- `CompareTo(string)`, and a sorted collection of strings built in the browser, order by the
  current culture (`a, A, b, B`), where they ordered by code unit.
- `IndexOf` and `LastIndexOf` given a `StringComparison` check a start and a count as .NET does,
  and one past the end throws `ArgumentOutOfRangeException`, where the browser clamped it and
  answered.
- A Guid parsed from text is lowercase, as .NET writes it.
- An enum value no member names, sent to a Server Action, is refused with a JSON error, where it
  was read as the enum's first member.
- A route's title, `[Page(Title = …)]` or `MapPage<T>(route, title)`, titles the document, where
  the app's `SetTitle` always won.
- A set or a dictionary the browser would answer differently stays out of the page: one with a
  comparer of its own, a sorted one in ordinal order, or one holding a class whose equality nothing
  can read. Decide on the server and keep the result.
- Hand-written JavaScript that reads a transpiled value meets its C# type: a dictionary is the
  runtime's class (`get`, `keys()`, `for...of`), a `long` constant is a BigInt, and the hydration
  payload's keys are the names the twin declares (`downloads`, not `Downloads`).

---

## To 0.2.0-preview.59

**What got simpler.** The code editor compares two texts: `CodeDiffer` finds what changed, by lines
and by words, and the diff view shows it side by side or inline, over two texts or one file of a
patch. A shortcut can answer only while the focus is inside its component, so two of one component on a
screen no longer answer the same keys.
And more of the C# a page runs in the browser answers what .NET answers: a number printed through
its format specifier, a date's fractional `Add*`, a `bool` read from text, `List.Remove`, a record
member's starting value, a class's default interface members, and the scope of a variable a pattern
or an `out` declares.

### A positional deconstruction of `CodeGrid` or `ShortcutBinding` takes three variables

```csharp
var (origin, cell) = grid;              // no longer compiles
var (origin, cell, _) = grid;           // CodeGrid gained Rows
var (chord, onPressed, _) = binding;    // ShortcutBinding gained Scope
```

Each gained a trailing optional member, so building one with two arguments compiles as before.

### The code editor's find answers inside the editor

Not a compile error. Cmd/Ctrl+F opens a `CodeEditor`'s find only while the keyboard is in that
editor. Anywhere else on the page the browser's own find opens, where the last editor mounted used
to take the keys wherever the focus was.

### The dark palette is lighter

Not a compile error. `PhotonTheme`, the theme the templates start from, re-solved its dark colours
so that text and controls clear APCA contrast: the primary blue goes from `#5CA2E8` to `#76BAFF`,
muted text from `#8B95A3` to `#ACB7C5`, and a strong border from `#3D4754` to `#4C5664`, with the
danger, success and info colours lifted the same way. An app that pins dark-mode screenshots will see
them move. An app on a theme of its own, or on `MaterialTheme`, is not affected.

---

## To 0.2.0-preview.58

**What got simpler.** The C# a page runs in the browser answers what .NET answers: a number's text
in both directions, a division by zero, a nullable's operators, a float's precision, a value's
default, a dictionary's miss. The code editor gets an engine of its own and takes its input the way each platform gives it,
and a published app no longer ships its C# inside its source maps.

### The code editor's types moved to `eQuantic.UI.Code`

```csharp
using eQuantic.UI.Primitives;   // CodeDocument, CodeEditorController, CSharpLanguage… are no longer found here
using eQuantic.UI.Code;         // add this
```

Thirty-five types: the document, the controller, positions and ranges, the highlighter, the history
and the keymap, the languages and the provider interfaces. The assembly arrives with
`eQuantic.UI.Components`, so the csproj does not change. `CodeSurface` takes an `ICodeSurfaceModel`
where it took a `CodeEditorController`, which only a host that builds a surface itself meets.

### `ListDetail` takes builders

```csharp
ListDetail(list: Inbox(), detail: Message())               // no longer compiles
ListDetail(list: () => Inbox(), detail: () => Message())
```

Each shape builds its own copy of the panes, so none is mounted twice.

### `StyleClass` and the rest of `eQuantic.UI.Web.Styling` are gone

`StyleClass`, `Spacing`, `Breakpoint` and `[CompileTimeEvaluate]`, with `StyleClass` and
`StyleClasses` on `HtmlElement` and `IComponent`. A `StyleClass` added a class name no stylesheet
defined, so nothing it did is lost: style an escape-hatch element with `HtmlStyle` or `ClassBuilder`.

### Thirteen icons took their upstream names

| was | is |
|---|---|
| `LucideIcons.Trash2` | `LucideIcons.Trash` |
| `LucideIcons.Building2` | `LucideIcons.BuildingComplex` |
| `LucideIcons.History` | `LucideIcons.RotateCcwClock` |
| `TablerIcons.BrandKakoTalk` | `TablerIcons.BrandKakaoTalk` |
| `TablerIcons.CurrencyRubel` | `TablerIcons.CurrencyRuble` |
| `TablerIcons.Foodsteps` | `TablerIcons.Footsteps` |
| `TablerIcons.GenderTrasvesti` | `TablerIcons.GenderTravesti` |
| `TablerIcons.Ikosaedr` | `TablerIcons.Icosahedron` |
| `TablerIcons.MoodConfuzed`, `MoodConfuzedFilled` | `TablerIcons.MoodConfused`, `MoodConfusedFilled` |
| `TablerIcons.SportBillard` | `TablerIcons.SportBilliard` |
| `TablerIcons.BrandAdobeAfterEffect` | `TablerIcons.BrandAdobeAfterEffects` |
| `TablerIcons.Physotherapist` | `TablerIcons.Physiotherapist` |

Each is the same drawing. `LucideIcons.Trash` itself now draws what `Trash2` drew, the can with two
lines, and no compile error says so.

### A published app writes no source maps

Not a compile error. A Release build writes none and a publish never takes one. A Debug build writes
them with the C#, for the browser's debugger. An error reporter that uploads maps itself sets
`<EQuanticSourceMaps>external</EQuanticSourceMaps>`, which writes them without the C#. Until now
every published app shipped its components' C# in its maps, `[ServerAction]` bodies included.

### `equantic.css` is no longer written

An app that linked `/_equantic/equantic.css` through `ConfigureHtmlShell` removes the link: the
generated sheet is inline already.

### The browser answers as .NET does, exceptions included

Not a compile error, and the one most likely to surface in a running page: code that leaned on
JavaScript's answer gets .NET's.

- `int.Parse("12abc")` throws `FormatException` where it answered 12, and a failed `TryParse` leaves
  0, not `NaN`.
- An integer division or remainder by zero throws `DivideByZeroException` where it rendered
  `Infinity` or `NaN`.
- `x += 1` on a null `int?` stays null where it became 1.
- A missing key on a `SortedDictionary`, a `SortedList` or a value-keyed `Dictionary` throws
  `KeyNotFoundException`, and a `TryGetValue` miss writes `default`.
- `true.ToString()` is `True`.
- `int x = default` is 0 and `new long[3]` holds longs, where they were `undefined` and plain
  numbers, and a filter written `o.Status != default(OrderStatus)` compares with the enum's zero,
  where every item passed it.

---

## To 0.2.0-preview.57

**What got simpler.** A component can be written over a base of your own, and a component the page
composes can load its own server data. Both were promised and neither held: a subclass of an app
base kept only its `Build` and died in the browser, and an `IServerPrefetch` below the page was never
called. The runtime also carries one committed copy of each transpiled module instead of two.

### The native declarations moved to `eQuantic.UI.Native.Hosting`

```csharp
using eQuantic.UI.Primitives;       // PhotonEntitlements, AppCategory… are no longer found here
using eQuantic.UI.Native.Hosting;   // add this
```

`PhotonCapabilityAttribute`, `PhotonEntitlementAttribute`, `PhotonEntitlements`,
`PhotonBundleKeyAttribute`, `PhotonBundleValueKind` and `AppCategory`. A Photon app already
references the hosting assembly — it is where `CreateApp` comes from — so this is one `using`. A web
app could never name them usefully and is not affected.

### `RangeValue` carries numbers only

```csharp
Progress(child, value: new RangeValue(0.45f, 0, 1) { Text = "Estimating" })   // no longer compiles
Progress(child, value: new RangeValue(0.45f, 0, 1), valueText: "Estimating")
```

The words moved to the node — `Progress.ValueText` and `Adjustable.ValueText` — because an
indeterminate bar has no number and lost its words along with it. **Coming from .55**, this is the
type's second change: `.56` renamed `AdjustableValue` to `RangeValue`, and `.57` moves `Text` off it.

### `SemanticNode` deconstructs into thirteen parts

```csharp
var (role, path, bounds, label, value, disabled, isChecked, expanded,
     current, selected, heading, live) = node;          // no longer compiles
var (role, path, bounds, label, value, disabled, isChecked, expanded,
     current, selected, heading, live, range) = node;
```

Constructing is untouched: `Range` is a parameter with a default.

### `ImageOptimizationState` is gone

It was written by `UseImageOptimization` and read by nothing. Read `ImageOptimizationOptions` from
DI instead, which is what the `/_equantic/image` endpoint does on every request.

### Four overloads became one each, and most calls still compile

- `UI.Glyph(glyph)` becomes `UI.Icon(glyph)`. `UI.Icon` and `new Icon` take an `IconGlyph`, with an
  implicit conversion from `Icons`, so `UI.Icon(Icons.Check)` is unchanged.
- `EmailRenderer.Render(component, theme)` binds to the `VisualNode` form, which a component already
  is, with the same parameters.
- `WebRealizer.Lower(node, theme, scale, styles)` is one method with `StyleSink? styles = null`.
- `CodeWriter.BeginScope(line, opener, closer)` is gone; the opener-and-closer form stays.

### `EQ2012`: a `[ServerAction]` on an abstract component

```csharp
public abstract class CardBase : StatelessComponent
{
    [ServerAction] public Task<string> Load() => …;   // EQ2012
}
```

The server registers an action under the CONCRETE component's name, so a stub on the base invoked an
id nothing served. Declare the action on the concrete component.

### A composed `IServerPrefetch` now runs

Not a compile error, but a change in what happens: a component implementing `IServerPrefetch` below
the page used to be skipped, and now its `PrefetchAsync` runs and its fields reach the hydration
payload. A component that implemented it expecting nothing will find that something does.

---

## To 0.2.0-preview.56

**What got simpler.** No member survives to keep an old shape alive. `TypeStyle` and `SemanticNode`
carried a constructor and a `Deconstruct` added so an assembly compiled against an older package
would still bind, and both are gone with the paragraph that explained them. An extension over the
vocabulary lowers like every other extension, so `node.Centered()` is `VisualNodeExtensions.centered(node)`
and the two mirrors plus the import-cycle seam that exemption needed went with it. That also closes a
hole no C# author could see: a component parameter named like a runtime member used to overwrite it
and take the page down in the browser with `centered is not a function`.

### `AdjustableValue` is `RangeValue`

```csharp
Value = new AdjustableValue(now, min, max)   // no longer compiles
Value = new RangeValue(now, min, max)
```

The same three numbers, the same optional `Text`. The name moved because a second node carries the
trio now: `Progress.Value` is a `RangeValue` too, and a progress bar is not adjustable.

### `WebFrame` takes its content as one value

```csharp
new WebFrame { Source = "https://example.com", Title = "Docs" }   // no longer compiles
new WebFrame { Document = "<p>hello</p>" }                        // no longer compiles
WebFrame(WebContent.Url("https://example.com"), "Docs")
WebFrame(WebContent.Document("<p>hello</p>"), "Note")
```

A frame shows a URL or inline markup and never both, which two `init` properties could not say. The
title is a constructor argument for the reason it exists at all: a frame nobody can name is one a
screen reader cannot announce.

### `Navigable` takes its handler first

```csharp
new Navigable(rows, onMove)   // no longer compiles
new Navigable(onMove, rows)
```

Children go last, the way every container in the vocabulary takes them.

### The chart factories mirror their records

```csharp
ChartSeries(name: "2026", values: [15, 21])   // no longer compiles
ChartSeries(Name: "2026", Values: [15, 21])
```

A positional record's parameters ARE its properties, so `new ChartSeries(Name: …)` and the factory
take one spelling between them. Only a NAMED argument breaks, and `CategoryAxis` and `ValueAxis`
changed the same way.

### `TypeStyle` and `SemanticNode` deconstruct into their real shape

```csharp
var (size, line, weight, tracking, maxScale, mono, italic) = style;            // no longer compiles
var (size, line, weight, tracking, maxScale, mono, italic, family) = style;
```

Both carried a shorter `Deconstruct` (and `TypeStyle` a matching constructor) so code compiled
against an older package would still bind. Constructing is untouched, since the new parameters have
defaults. Only the deconstruction changes, and the compiler names the arity it wants.

### `LinkRegion` and `RealizeResult` carry more

```csharp
var (bounds, destination) = region;          // no longer compiles
var (bounds, destination, path) = region;
```

A link region now knows the layout path it came from, which is what lets Tab reach it and activate
it on Photon. Only a host reading the realized regions is affected, and `RealizeResult`'s constructor
grew for the same walk.

## To 0.2.0-preview.55

**What got simpler.** Every dispatch over the vocabulary is a visitor now: the layout engine, the
Photon paint pass, the web realizer, the server's DOM, the semantics walk and both email
alternatives. A node that a realizer forgot is a compile error instead of a default arm, which is
how `Navigable` and `WebFrame` were found measuring as a silent zero box. The twenty wrappers that
hold one child share a base, `SingleChildNode`, where four hand-kept lists used to disagree in eight
places. It shows on a native screen: a `Text` inside a `Pressable`, a `Link` or a `Hoverable`, in a
`Row` too narrow for it, now truncates like a bare `Text` instead of running 128dp past the row's
edge. And a slider says what it holds, on the web and to VoiceOver and TalkBack.

### `ButtonStyles` is gone

It was a view over `Sizing`, and the ladder is now the only statement of a control's metrics. Each
field of `Metrics(size, density)` was already produced by the rung it now names, so no number moves:

```csharp
ButtonStyles.MinWidth                          // → Sizing.ButtonMinWidth
ButtonStyles.Metrics(size, density).Height     // → Sizing.Height(size, density)
ButtonStyles.Metrics(size, density).PadX       // → Sizing.PaddingX(size, density)
ButtonStyles.Metrics(size, density).Gap        // → Sizing.Gap(size)
ButtonStyles.Metrics(size, density).LabelSize  // → Sizing.LabelSize(size, density)
ButtonStyles.Metrics(size, density).IconSize   // → Sizing.Icon(size)
ButtonStyles.Metrics(size, density).Radius     // → Sizing.Radius(size)
ButtonStyles.Metrics(size, density).Hit        // → Sizing.HitTarget(size, density)
```

### `FlexNode` is host-only

```csharp
FlexNode container = row;      // EQ2010 in a component
```

The runtime never exported a twin for `FlexNode`, so a client component that named it compiled and
then died at hydration on "does not provide an export named". eqc now says so at the call site.
Name the concrete node, `Row` or `Column`, instead. `Row(...).With(child)` keeps compiling, because
the fence asks what a member was reached through. Server code and the native track are unchanged.

### EQ2111 where a service lookup has nothing to key on

A `GetService` call with neither a type argument nor an argument used to emit `getService()`, which
the runtime cannot answer, because its registry is keyed by the interface NAME. Nothing reported
it. It is now EQ2111, the error the other path to the same situation already gave. If your build
stops here, that call was already returning nothing in the browser on `.54`: pass the type.

### An `Adjustable` with no value announces `group`

ARIA requires `role="slider"` to carry `aria-valuenow`, and every slider the SDK shipped carried
the role without the value. The role is derived from the value now. An `Adjustable` at its default
role is a slider when it has a `Value` and a `group` when it has none, which is what a focusable
container the arrow keys adjust is. A value on `Tablist` or `Radiogroup`, roles that carry none, is
not emitted.

```csharp
Adjustable(track, onAdjust, value: new AdjustableValue(now, 0, 1000) { Text = "R$ 400" });
Slider(budget, onBudget, valueText: "R$ 400");
```

The shipped `Slider` hands over the value its thumb is drawn from, and `valueText` gives words in
place of the number, because only the app knows what its numbers mean.

## To 0.2.0-preview.54

**What got simpler.** Geometry has one home. `Rect`, `Point` and `Size` were declared in the native
engine and copied four times to reach the places that needed them; they now live in
`eQuantic.UI.Primitives` beside the rest of the vocabulary, so a component, a chart and a realizer
all name the same type. A painter takes that box instead of four loose floats. And the node
hierarchy is closed, which means a realizer missing a case is a build error rather than a node that
silently fails to draw.

**Correction to `.53` first, because it shipped wrong.** `.53`'s entry said a truncated native label
"now ends in `…`". The mark was right and the PLACE was not: we passed CoreText the constant `2`
believing it meant truncate-at-end, and `2` is `kCTLineTruncationMiddle`. So on macOS `.53` cut
labels in the MIDDLE — "Documents and Settings" became "Docum…ttings". `.54` puts the ellipsis at
the end, where the entry always claimed it was. Found by a consumer, not by us.

### Geometry moved to Primitives

`Rect`, `Point`, `Size`, `RRect` and `Matrix2D` moved from `eQuantic.UI.Native.Engine` to
`eQuantic.UI.Primitives`. A source rebuild is the whole migration — both assemblies ship in the same
SDK at the same version — and only a consumer holding a compiled reference relinks. No type
forwarders: in preview a break is free, and a forwarder is a second name for the one type we just
finished removing four copies of.

The same move, same reason, for `SemanticRole`, `SemanticCheck` and `SemanticNode`, out of
`eQuantic.UI.Native.Components`.

### `Point`'s operators are host-only, and so are `RRect` and `Matrix2D`

```csharp
var middle = a + b;          // EQ2010 in a component
```

JavaScript cannot overload an operator, so `a + b` on two `Point`s emitted JavaScript's own `+` and
concatenated two objects into `"[object Object][object Object]"`; `a * 2` produced `NaN`. It did
this silently, which is why it is now a build error instead of a page that renders the wrong number.
On the server and in the native track they work as before. In a component, write the arithmetic out:

```csharp
var middle = new Point(a.X + b.X, a.Y + b.Y);
```

`RRect` and `Matrix2D` are fenced whole — they are what a rasterizer consumes, and a page naming
`Matrix2D` was emitting an import for a symbol the runtime does not export.

### `ICanvasPainter` takes a box and a point

```csharp
void FillRect(Rect box, ColorToken color, float cornerRadius = 0);
void FillCircle(Point center, float radius, ColorToken color);
void Line(Point from, Point to, ColorToken color, float strokeWidth);
Size Size { get; }
```

Only an author of a CUSTOM painter changes anything. Code that draws on the painter we hand it is
untouched. The four floats were always the four a `Rect` is, spelled out at every call.

### The runtime's route surface

`routeData()` and the `RouteData` type are gone. `RouteValues.from(params, query)` and `RouteValues`
replace them, and `getCurrentRoute()` still exists and answers a `RouteValues` — one rename and one
import. Two behaviours changed with it:

- `param` and `query` answer `null` where the TypeScript answered `undefined`, because C#'s `Param`
  returns `string?`. `??` is unaffected; an `=== undefined` comparison is not.
- A repeated query key answers its FIRST value on both sides. `?tag=a&tag=b` reached a page as
  `"a,b"` from the server and `"a"` in the browser; now both say `"a"`.

### `RenderContext`'s service surface is one method

Five members went, not one: `ServiceProvider`, `SetGlobalServiceProvider`, `SetScopedServiceProvider`,
`RegisterService<T>` and `TryGetService<T>`. What remains is `GetService<T>()`, and it returns `T?`
where it used to return `T`.

```csharp
context.RegisterService(new Clock());        // gone — register with the app's own container
var clock = context.TryGetService<IClock>(); // gone
var clock = context.GetService<IClock>();    // now T?, so the null check is yours
```

`TryGetService` never had a twin at all — the transpiler emitted `context.tryGetService(...)`, a
method the runtime has never had, so any component calling it was already broken in the browser.

### `Navigator.Go`'s parameter is `destination`

```csharp
Navigator.Go(href: "/reports");   // no longer compiles
Navigator.Go("/reports");         // always fine
Navigator.Go(destination: "/reports");
```

A positional call is untouched. Only a NAMED argument breaks, which is the kind of break a compiler
reports clearly and a reader of release notes never expects.

### `BarRect` carries a `Rect`

```csharp
public sealed record BarRect(int Category, int Series, Rect Box, bool Negative, bool DataEnd);
```

It was eight positional parameters with `X`, `Y`, `Width` and `Height` spelled out. The generated
constructor, the `Deconstruct` and those four properties went with the change: read `bar.Box.X`
rather than `bar.X`, and construct with a `Rect`. Only code that reads the solved chart geometry
directly is affected — `BarChart` itself is untouched.

## To 0.2.0-preview.53

**What got simpler.** A brand code face works for the theme that has one — `IAppTheme.MonoFamily`
shipped in `.51` and was inert for exactly the themes it was built for, so if you named the face at
every call site to work around that, you can stop. A bookmark link lands in the same place cold and
warm. A spreadsheet exists in the server's HTML. And the native layout engine carries no mutable
state, which changes nothing you write and a good deal of what anyone reading it has to hold.

**Nothing breaks.** No API moved, nothing was renamed, and the one source change is inside the
native layout track whose only caller is the SDK itself.

### A role's face is a default, not a choice

`MonoFamily` did nothing for the normal way of branding type:

```csharp
public TypeStyle Type(TypeRole role) => Base.Type(role) with { Family = "IBM Plex Sans" };
```

Every role names a face, so the theme's code face always found `Family` already set and stepped
aside on the rule that a style which NAMES a family keeps it. Nothing about that family was chosen
for the text in question — it came from the ROLE. So the feature worked for a theme that leaves
`Family` null and was inert for one that does not, which is backwards.

**What changes for you:** if you named the code face at each call site to work around this, those
lines are now redundant rather than wrong.

### A cold load with a fragment lands where a warm one does

`.52` fixed this and the fix did not work. The measurement that explains it is worth keeping:

```
cold, loadEventEnd 1310 ms  →  correct
warm, loadEventEnd   36 ms  →  wrong
```

**The faster the page, the more reliably it failed.** The `.52` correction took its one chance at
`load`, and `load` can fire BEFORE the browser performs its fragment jump. A returning visitor is
almost everyone, and was always in the broken column.

It watches frames now, bounded by a budget once the document completes and by a wall clock whatever
the page does — and it retires when the reader navigates, so it cannot follow them into another
page.

**Nothing to change in your code.** A scroll nudge you added to work around this is now redundant.

### A spreadsheet exists in the server's HTML

`SheetSurface` had no arm in the web realizer, so SSR wrote an empty `<span>` where the browser
draws a grid. Since the day it shipped: a crawler never saw the data, a reader without scripts saw a
hole. The server now writes the grid, its child, `role="grid"`, its name and a `tabindex`.

`CodeSurface` is deliberately not included yet — the client appends a caret to every editor, so a
server tree with only the child is one element short of what hydration expects, and that shape is a
decision still to take.

### A cut line ends one way

`ITextMeasurer` has promised a trailing ellipsis since it was written, and a cut line ended four
different ways. CoreText truncates in its own layout now, so the width reported includes the mark
and the glyphs drawn are that same line.

**How you find it:** a truncated label on macOS ends in `…` and measures a little wider than before,
because a truncation runs to the character where a wrap stops at the last whole word. If you keep
pixel goldens of your own over truncated native text, they move once. DirectWrite still cuts without
a mark.

> **Correction, and it is `0.2.0-preview.53` that is wrong.** That release cuts the MIDDLE out of a
> truncated label on macOS — `Replace hardco…with IAppTheme` — not the end. We passed CoreText's
> truncation constant `2` with a comment calling it `kCTLineTruncationEnd`, and `CTLine.h` says 2 is
> `kCTLineTruncationMiddle`. So the mark is there, in the wrong place, and the web realizer beside
> it cuts at the end as the design system asks. Fixed after `.53`, with the assertion that was
> missing: two strings that share a head must cut to the same width. Only native text is affected —
> the web was always right.

### `LayoutConstraints`, if you host the layout engine

Native layout only. `LayoutContext` no longer carries `IndeterminateWidth`, `IndeterminateHeight`,
`StretchWidth` or `StretchHeight` — those are facts about what a parent offered a child, so they
travel in the child's constraint. `LayoutEngine.Layout` gained an optional `rootStretch`.

Behaviour-neutral and measured that way: the pixel goldens are untouched and allocation is eight
bytes per frame LOWER on both paths, because the context object is four fields smaller.

## To 0.2.0-preview.52

**What got simpler.** One thing you can stop working around: a bookmark link lands in the same place
whether the reader followed it inside your app or pasted it into a fresh tab. If you had a scroll
nudge of your own in front of that, it can go.

**Nothing breaks.** No API moved, nothing was renamed, and there is no behaviour here you have to go
looking for — the one change is a fix you would have noticed as a reader.

### A cold load with a fragment lands where a warm one does

Opening a link like `/privacy#rights` in a fresh tab left the target UNDER the sticky header, while
navigating to the same fragment from inside the app landed it correctly. That pairing is the whole
diagnosis: `scroll-margin-top` reading the measured chrome height was right, and only the ORDER was
wrong.

The chrome is measured after a render pass, so on a cold load the browser has already jumped with
the height still unknown. A correction existed for exactly that and had one chance, which it spent on
the MEASUREMENT rather than the correction — and because the browser re-runs its jump as late content
settles the layout, that measurement often landed while the target was still far down the page.
Nothing to correct, chance gone.

It now spends the chance on the correction, and books a second one on the document's own `load`,
re-measuring the chrome then rather than trusting the number that booked it — a bar that wraps, or
grows with a late webfont, is taller at `load` than at first paint.

**How you find it:** open a bookmark link into a long page in a fresh tab, with a sticky header on
that page. The section heading used to sit behind the header; now it sits below it.

**Nothing to change in your code.** If you added a scroll nudge to work around this, it is redundant
rather than wrong.

## To 0.2.0-preview.51

**What got simpler.** A brand typeface is one property on your theme (`TypeStyle.Family` per role,
`IAppTheme.MonoFamily` for code) instead of a `StyleOverride` at every call site, and a face the
machine lacks is NAMED on the run line instead of silently substituted. `Text.Align` works on Photon,
so centred text no longer needs a box around it. A laid-out node knows its `Parent`, so "where am I"
stops being a parsed path string. And two mysteries became build errors with remedies: one that
only ever appeared at hydration (`EQ2010`), and one that named a generated file you had never seen
(`EQ3006`, an adopting app that kept its own `Main`).

Nothing was renamed. One member changed shape. Five behaviours changed under code that still
compiles, and a compiler cannot help you with those, so each says how to find it.

### `LayoutNode.Children` is read-only — the only source break

```csharp
public IReadOnlyList<LayoutNode> Children { get; }   // was List<LayoutNode>
```

`node.Children.Add(child)` no longer compiles. Every laid-out node now carries `Parent`, recursively
to the root, and attaching is the engine's job so the link cannot be forgotten. Reading is unchanged,
and `foreach (var child in node)` — iterating the NODE, not the list — allocates nothing on the
per-frame paths.

### `EQ2010` — a host-only symbol named from a component

A component calling `FaceName.Usable(...)` or reading `FaceResolution.Unresolved` used to compile,
emit, and die at hydration on "does not provide an export named" while SSR kept answering 200. It is
a build error now. Move the call to a `[ServerAction]`, a `[ServerOnly]` class, or a realizer. The
fence is per SYMBOL, so `FaceName.IsWellFormed` still crosses while `Usable` does not.

### A Mac in dark mode opens the app in dark mode

`PhotonOptions.Mode = null` has documented "follows the system" since it existed, and the macOS shell
answered Light unconditionally — the one target of four that did not honour it.

**How you find it:** open your app on a Mac with dark mode on. If you were relying on the old
behaviour, say so with `Mode = ThemeMode.Light` rather than relying on a bug.

### Photon honours `Text.Align`

All three text services cut their raster tight to the longest line and drew every line at x=0, so
`Text.Align` had nowhere to go and was dropped.

**How you find it:** any `Text` that set `Align` and looked left-aligned on Photon now moves. A Row
or a hand-placed box you added to work around it will now double-centre.

### A regional culture falls back through its parent

The client's flat string catalogue was folded from the NEUTRAL culture alone, so `pt-BR` skipped
`pt`: a key translated once in `Strings.pt.resx` came back in ENGLISH on the client while the server
rendered it in Portuguese.

**How you find it:** a regional culture whose parent carries translations shows more of them now. Keys
you copied down into the regional `.resx` to work around this are now redundant rather than wrong.

### `Variant.Link` carries its ink in `Base` and `Pressed`

The theme had both transparent with the ink in `OnBase`, and the pressed ink did not exist at all, so
the pressed-text swap `Button` defers had nothing to swap to. A custom theme or realizer reading
`Colors(Variant.Link).Base` now gets a colour. Nothing FILLS a Link, so the ink sits there without
painting a rectangle — what a Link never has is a fill, and that is the `Subtle` slot.

### Web styling: the role styles the class, the node styles the element

The face, the slant, the mono stack and a code role's white-space moved from inline styles into the
`.eq-type-*` class. The client's lowering cannot read the theme's type scale, so a role property
emitted inline by SSR was dropped on the first re-render — a hydration mismatch, not a cosmetic one.

**How you find it:** hand-written CSS overriding an inline `font-family`, `font-style` or
`white-space` on our text now competes with a class instead of an inline style, so it wins where it
used to lose. Entry controls take their face from `.eq-entry.eq-type-*` rather than an inline
`font-family: inherit`.

## To 0.2.0-preview.50

**Nothing was renamed and nothing was removed.** What this release changed is four behaviours under
code that still compiles, and one package that is a different thing. A compiler helps you with the
last one only, so each of the others says how to find it.

### `IWorkspace.OpenUrl` hands over only the schemes your app opens

Handing a URL to the operating system hands it to whatever claims its scheme: `https` reaches a
browser, `file:` launches what the path names, and any scheme another app registered runs that app.
A link that arrived in content must not get to pick among those, so `OpenUrl` now consults one
policy first. It hands over `http`, `https`, and every scheme you already declared with
`builder.Bundle.UrlScheme(…)`. Anything else is one line in `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto:
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // another app's scheme, or the system's
```

**How you find it:** the call returns `false` and the realization logs a warning naming the scheme
and the exact line that would open it, so the first click tells you. It does not throw, because the
policy exists for URLs your app did not write. `CanOpen` applies the same policy, so a button gated
on it disappears for exactly the links `OpenUrl` refuses.

`file:` cannot be opted into. Use `OpenFile` or `Reveal`, which take a path, check it exists and
never launch a folder. And `builder.Bundle.UrlScheme("acme://")` now throws at its own line rather
than writing a manifest entry that matches nothing.

### `VisualNode.Key` now does what it always said it did

`Key` has been documented as reconciler identity since the vocabulary existed, and neither realizer
read it. Both read it now, which is a fix: a virtualized list that slides its window stops
renumbering its children, so the focus ring stops walking off the row it was on.

**How you find it:** it makes real a contract nothing was checking. Duplicate keys among siblings
used to be harmless because nobody read them. If you build a key from your own data, `row.Key` in a
`DataTable` being the shape to look for, confirm it is unique within its list.

### Focus scrolling jumps instead of gliding

Moving focus snaps the target into view. A glide had not arrived on the frame that draws the focus
ring, so a keyboard walk could read the ring as off screen. A wheel or a drag still glides.

### Two layout fixes that can move something

A stack now measures its children against its own box, where it was offering them the incoming
constraints, so a `Fill` child in a fixed-height stack measured zero under a scroll view. If you
pinned a height to work around that, the pin can come out. And a canvas with handlers keeps the
pointer, where a `Stack`'s layers were switching `pointer-events` off and every hover fell through.

### `eQuantic.UI.Charts` is a different package

The only compile error here, and the one nobody is likely to meet: none of the three apps that track
this SDK referenced that package. It used to be a small shared assembly for the two web-only
wrappers; it is now the write-once chart library, and the three types moved into the wrappers that
use them.

| If you used | It is now |
|---|---|
| `eQuantic.UI.Charts.IChart` with the Chart.js wrapper | `eQuantic.UI.Charts.ChartJs.IChart` — change the `using` |
| `eQuantic.UI.Charts.IChart` with the ApexCharts wrapper | `eQuantic.UI.Charts.ApexCharts.IChart` — change the `using` |
| `ChartData<T>`, `Dataset` | Same name, same namespace; they ship inside `eQuantic.UI.Charts.ChartJs` now, which you already reference |

If you use the wrappers through their own packages, you have nothing to do. Only a project that
referenced `eQuantic.UI.Charts` directly for those types has to move.

## To 0.2.0-preview.49

**`eQuantic.UI.Core` no longer exists.** It was never one assembly: it was four unrelated things
sharing a name, and every web app installed all four to use some of them. Each part moved to its
only consumer.

| What | Where it lives now |
|---|---|
| `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]` | `eQuantic.UI.Primitives`, beside the other contract attributes |
| `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder` | `eQuantic.UI.Web`, where the DOM is realized |
| `SeoBuilder`, `MetadataCollection`, `AssetCollection`, `IRequireAssets` | `eQuantic.UI.Server.Metadata` / `eQuantic.UI.Server.Assets` |
| `ImageOptimizationState` | `eQuantic.UI.Images` |

**Start by assuming the line is dead.** On one site, 31 of 36 files that imported Core used nothing
from it at all. The instinct is to look up where each name went; for most files the answer is
nowhere. Delete the `using`, compile, and let the compiler name the few that need something.

For the ones that do, it is one of four:

- The file **also imports `eQuantic.UI.Primitives`** → delete the line. This was 45 of 51 files on
  one site, and 18 of 18 in the SDK's own samples.
- The file **uses only a contract attribute** and does not import Primitives → change the line to
  `using eQuantic.UI.Primitives;`.
- The file **uses a DOM type** → change the line to `using eQuantic.UI.Web;`.
- The file **imports a sub-namespace** such as `eQuantic.UI.Core.Metadata` → the table above says
  where it went. These are the easy ones to miss, because they do not look like the line you grepped
  for.

**A namespace can also live in a string.** If your app generates, templates or compiles C# of its
own, a playground or a code sample being the usual case, the compiler cannot see those. Grep the
string literals too.

**Three fixes you may have been working around.** An anchor offset regression from .48 is corrected,
so remeasure any offsets you tuned against it. `[ServerOnly]` on one declaration no longer silences
the whole partial. And an `AssemblyName` ending in `.App` stops losing the executable.

## To 0.2.0-preview.48

**The pre-write-once component model is gone.** This is the largest deletion the project has made,
and the first release where "breaking" means something. If your app is written against the
write-once vocabulary — `StatelessComponent`/`StatefulComponent` from `eQuantic.UI.Primitives`,
`VisualNode`, the factories — **nothing changes for you**. The three samples build untouched.

What was removed, all of it from `eQuantic.UI.Core`:

| Gone | If you used it |
|---|---|
| `StatelessComponent` / `StatefulComponent` built on `HtmlElement`, `ComponentState`, `ComponentState<T>`, `InputComponent<T>` | Move to the write-once model: state and lifecycle live on the COMPONENT, so a separate state class becomes fields plus `OnMount` — see [Architecture](Architecture#4-server-actions) for the shape |
| `IIconProvider` | There is no provider any more. A `.svg` in `Assets/` becomes a `Vectors.Mark`, and a hand-written glyph is an `IconGlyph` property — see [Icons](Icons#your-own-icons) |
| `SvgElement` | `HtmlElement("svg", …)` on the web, or a `Vectors.Mark` for something that has to work on all three targets |
| `ComponentAttribute` | It marked nothing the compiler read. Delete it |
| `Styling/Colors`, `Styling/Animations`, `Styling/EQ` | CSS values as strings, which the product principle rules out. Use `ColorToken`, `Space`, `TypeRole` and the transition channels — see [Styling](Styling) |

The TypeScript half went with it: 260 lines of `core/component.ts`, and the `ComponentState` export.
A runtime bundle you have vendored by hand needs replacing rather than patching.

Also removed: the three unpackaged template trees under `Templates/content/`. Nobody could scaffold
them (`dotnet new equantic-app` has always used the write-once ones), but they were in the
repository teaching the wrong model to anyone who opened the folder.

**Why now.** The SDK is preview and every consumer is one of our own projects. Doing this after 1.0
would mean carrying two component models and a compiler that reads both, for the sake of code that
nobody outside this repository ever wrote.

### And three renames, because the vocabulary stopped speaking the web's language

These bite an ordinary write-once app, unlike everything above. The rule behind them is one this
project already had and had not finished applying: the abstract layer names what a thing IS, not
what one target calls it.

| Was | Is | Why |
|---|---|---|
| `Sticky` | `Pinned` | "Sticky" is CSS's word for it. A node that stays put while its container scrolls is pinned on every target |
| `ZIndex` (on `Positioned`) | `Layer` | A z-index is a CSS coordinate. What the node declares is which layer it is in |
| `Alt` (on `Image`) | `Label` | "Alt text" is HTML's name for an accessible name. The same string becomes an `accessibilityLabel` on the phones and a semantics label on Photon |

The compiler will not help you here: these are renames, so the old names simply do not resolve.
`Sticky` is the one to grep for first, because a pinned header is the shape almost every app has.

## To 0.2.0-preview.47

**Nothing breaks.** Said plainly because the previous release broke four things and the question is
now reasonable. Everything below is new surface, and existing code compiles unchanged.

The one behaviour that CHANGES without a compile error: a macOS app's `.app` bundle now comes from
`dotnet publish` rather than from the build output, and it lands inside the publish directory. A
script that copied the bundle from `bin/<config>/<tfm>/` after a publish is still copying the
development one — point it at `bin/<config>/<tfm>/<rid>/publish/` instead.

If you turn on `PublishTrimmed` for the first time here, that is now supported and it was not
before: a trimmed Photon app used to open its window and ignore every setting, silently. Trim
warnings are zero on the sample; if you see one from your own code, it is yours.

## To 0.2.0-preview.46

Four things stop compiling. All four have a one-line fix, and none of them is a behaviour change in
your own code.

### An icon is a glyph; a child is a node

`Icons.Heart` no longer converts to a node on its own, so a component that wants a CHILD wants
`Icon(...)` around it:

```csharp
// before
new IconButton(Icons.Heart, onPressed: Like)
new EmptyState(Icons.Search, "Nothing here")
SelectedGlyph = Icons.HeartFilled

// after
IconButton(Icon(Icons.Heart), onPressed: Like)
EmptyState(Icon(Icons.Search), "Nothing here")
SelectedGlyph = Icon(Icons.HeartFilled)
```

The errors are `CS1503` and `CS0029`, and one site reported ten of them.

The conversion was removed rather than fixed because it could not be made to work: an implicit
conversion on a framework type is silently DROPPED when the component crosses to JavaScript — the
twin declared the glyph type and the call site emitted the raw string — so the same source built
one thing on Photon and another on the web. A node is the same node on both.

### The generated factory resolves capabilities itself

A component that takes a capability through its constructor no longer takes it through its factory:
the factory asks the container. So the arity drops, and the error reads as if your own generated
surface lost an overload:

```text
No overload for method 'ThemeToggle' takes 1 arguments
```

```csharp
ThemeToggle(controller)   →   ThemeToggle()
```

This is the point of the change — a site was threading an `IThemeController` through two
constructors to reach one button — but the first error you meet does not say so.

### Server-only types need to say so

The compiler walks further than it used to, so a type that only ever runs on the server and happens
to live in the web project now fails with `EQ2004` on things like `CSharpCompilation.Create`,
`Stopwatch.StartNew` or `LoggerExtensions.LogInformation`. Mark the TYPE:

```csharp
[ServerOnly]
public sealed class PlaygroundCompilation { … }
```

### The Roslyn pin moved to 5.9.0

`eQuantic.UI.Compiler` pins `Microsoft.CodeAnalysis.CSharp` 5.9.0. A project that references
`Microsoft.CodeAnalysis.CSharp.Features` for its own tooling has to move to 5.9.0 in the same
commit, or restore fails with `NU1107` — naming your test project rather than the SDK.

---

## Before that

Earlier releases are not covered here: this page starts where it starts, rather than pretending to
a history nobody recorded at the time.
