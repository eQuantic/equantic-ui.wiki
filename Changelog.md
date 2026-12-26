# Changelog

<!-- eq:releases -->

Every release of eQuantic.UI, newest first: what it brought, and where to read the rest. What a
release asks you to change in your code is in [Upgrading](Upgrading), and what comes next is in
[Roadmap](Roadmap).

On the site, the version menu at the top works here as on every page: choose a release, and each
entry that came after it says which release brings it.

From 0.2.0-preview.49 on, an entry is the summary the release was published with. Earlier releases
shipped without notes, so their entries list what was committed between one tag and the next: what
is new, what changed a contract, what was fixed.

## 0.3.0-preview.3

*December 26, 2026* · [What to change](Upgrading#to-030-preview3) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.3.0-preview.3)

Text grows the way each design language states it: a role names its own growth, and the web follows the browser's text size. A component reads the mode the app draws in from its context, so a light and dark switch is right on every target. Buttons, toggles, links, lists, trees and a pressable take every knob as an argument, and a button's kinds are the theme's to state. The code editor completes C# from its project, explains it, leads to where it is written, and finds by pattern and replaces. A sheet computes 113 functions, named in the page's language. A table wider than its room scrolls sideways, an open panel stands over the page, and one set of rules says where a layer starts and where the focus goes back. A page can stop the work it asked the server for, what it holds beside its data comes back as objects of their own classes, and a type the browser does not have fails the build where a page names it. The app's options follow one rule, and a deployment sets them in its configuration. A page downloads only the capabilities and the surfaces it uses, and a Photon frame shades only the pixels it paints.

## 0.3.0-preview.2

*December 22, 2026* · [What to change](Upgrading#to-030-preview2) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.3.0-preview.2)

A screen is written as calls: every factory takes a key, so a list keeps each item's element, focus and state when it reorders, and a text, an image, a text field, a picker, a panel, an overlay and the status components take their knobs as arguments. A scroll view gains a grid that builds only the rows in view, and headers that pin or collapse. A component holds the keyboard focus as a node, and moves it in order or by direction. A Photon app follows the contrast and the less motion a person asks their system for, and a component reads that request on every target. A theme carries typed records of its own and steps a colour up at each contrast level its language defines. A formula is written with help: coloured references, Point mode, F4 and completion. A regular expression answers in the browser as .NET's does. The server needs one call: MapUI answers the Server Actions too, and what answers an anonymous request leaves compressed. What an app sets outside C# is named Eq…, and a build that still uses an old name says what to write instead.

## 0.3.0-preview.1

*December 12, 2026* · [What to change](Upgrading#to-030-preview1) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.3.0-preview.1)

A page downloads the components it reaches and nothing else. The runtime a page loads first is a core of 179,689 bytes gzip, from 425,369 in 0.2.0-preview.80: the component library left it, a static class that holds no state crosses as functions, and the document preloads the modules its page imports, so a first load fetches them in one round. A sheet holds the value each cell means and calculates Excel's formulas, in the browser and on Photon, with references that follow the grid. A component hears the app shown, hidden, paused and resumed, on every target. A screen reader hears where a field's caret stands and that a field is a password's, on Windows and Android, and a code surface says it is invalid. On Windows a Photon app publishes with Native AOT, and Android sets a shipped variable face at its weight.

## 0.2.0-preview.80

*December 10, 2026* · [What to change](Upgrading#to-020-preview80) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.80)

A scroll view composes slivers: CustomScrollView lays them out along one axis, SliverList builds only the rows in view, and ListView is rebuilt on them. Dialogs, notices, the empty state, the avatar, the tooltip and navigation take the developer's own content as nodes. A part that draws no words takes a name of its own with Semantics. On Windows, Narrator reads a Photon window through UI Automation, a window takes the files a person drops on it or picks, a shipped variable face is set at its weight, and a cut line ends in an ellipsis. An interface's default event reaches every twin, and an accessor is never a Server Action.

## 0.2.0-preview.79

*December 7, 2026* · [What to change](Upgrading#to-020-preview79) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.79)

A block dragged freely over a grid lands where it is dropped: DropZone and DragItem carry it by pointer, finger and keyboard, snap it to the zone's steps and report where it landed, on the web and on Photon. A NumberInput or a MoneyInput that takes a negative value opens a keyboard with the minus, and a value field is never autocorrected on the web. On Photon, a box anchored at both edges of a stack spans them, as it does on the web.

## 0.2.0-preview.78

*December 6, 2026* · [What to change](Upgrading#to-020-preview78) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.78)

A page drawn for a cookie is hydrated in a test as it is drawn: HydrationOptions.Cookies names the cookies the browser holds, and HydrationAssert keeps the ones each redirect sets, for the page, its window and its server actions. A NumberInput or a MoneyInput whose min is below zero opens a keyboard with a minus on every phone, through two new kinds of entry, SignedNumber and SignedDecimal. An upload's refusal says why in the page's language, on the page and from the server.

## 0.2.0-preview.77

*December 5, 2026* · [What to change](Upgrading#to-020-preview77) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.77)

Dialogs, menus and notices take a style of their own: thirteen components take their family's slot record as style:, laid over the theme's for that instance alone, and a menu takes an item builder that draws its items as the app likes while a reader still hears their labels. UI.Menu, UI.Popover and UI.BottomSheet are new. A page that draws a WebFrame hydrates in HydrationAssert, its frame left empty with nothing fetched, and the server writes a frame's size as the browser does.

## 0.2.0-preview.76

*December 5, 2026* · [What to change](Upgrading#to-020-preview76) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.76)

A field's title, helper and error are content: a node, a row with an icon and words, and the field is named by the words it draws, with a semantic label for a name that is not drawn. A button, a chip, a checkbox and a radio group show the developer's own content in the control's look. A field's edits can pass through a formatter, and MaskFormatter is a mask in .NET's own MaskedTextProvider language that answers what .NET answers. Lists, cards and tables take a style of their own, and a table builders for its headings and cells, and a list row, an accordion section and a revealed action take the developer's own content. A WebFrame and the page in it talk: the frame hears what the framed page posts and posts to it, the framed page takes IFrameHost, and the app names the pages that may frame it and be heard.

## 0.2.0-preview.75

*November 30, 2026* · [What to change](Upgrading#to-020-preview75) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.75)

A subtree fades along a gradient of opacities, linear or radial, on the web and on Photon alike. The SDK's own code is written in C# 15 on .NET 10, while its public surface stays C# 14, so an app installs and writes nothing new. A calendar heads its columns with the culture's short day names, starts its week on the day the app names, and opens in a sheet on a phone. Buttons, selection controls and progress take a style of their own, and a radio group an option builder. A Server Action validates its arguments before it runs, and a form shows the verdict on its fields. A part names or describes the dialog, group or field it stands beside, and a component lays out its children with a delegate written in C#.

## 0.2.0-preview.74

*November 29, 2026* · [What to change](Upgrading#to-020-preview74) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.74)

A box tiles a grid, a vector drawing or an image behind its content, with what the CSS backgrounds model gives a page, on Photon too. An anchored panel stays inside the viewport, and a date picker's calendar hangs under its field's end. A Photon window composites its layers and blurs its backdrops, and a Photon gradient runs along CSS's line and mixes its stops as the browser does. Navigation takes a style of its own and builders. An icon, a drag and a key follow the direction the page reads, and a select is named by its label.

## 0.2.0-preview.73

*November 27, 2026* · [What to change](Upgrading#to-020-preview73) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.73)

A box hands the text and icons inside it their look, and a string is a node. Text runs right to left on the web. A LayoutBuilder builds its child against the room its parent gives it, and a gesture of the app's own competes for the pointer with the SDK's in one arena. Twelve inputs and pickers take a style of their own. Uploads hold many files at once and several instances of an app, and a Server Action states how long the browser waits for it.

## 0.2.0-preview.72

*November 22, 2026* · [What to change](Upgrading#to-020-preview72) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.72)

Arithmetic answers in the browser what it answers on .NET. An int and a long wrap in the default context, and Enumerable.Sum, Abs and CopySign throw where .NET throws. A closed dialog gives the focus back to its opener on the web and on Photon, or to the control in its place when the opener is gone. Photon's modal layers hold the Tab walk. Every referenced project gets factories, and Uri's escaping is .NET's.

## 0.2.0-preview.71

*November 21, 2026* · [What to change](Upgrading#to-020-preview71) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.71)

The SDK writes what an app kept by hand: a catalog's accessors from its .resx, the SDK's version in global.json alone, and factories for the components of a referenced project. A page carries only the strings it reads and the adaptive arm the window resolves, a GlobalKey keeps a component's state across a move, a page's hydration is tested with HydrationAssert, and the build refuses three things that broke only in the browser.

## 0.2.0-preview.70

*November 21, 2026* · [What to change](Upgrading#to-020-preview70) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.70)

A field says what it takes: an email, a phone, a URL or a number opens the keyboard and the autofill made for it on every target, and MoneyInput and NumberInput write and read an amount or a count in the culture. A carried item looks as the theme says, a tree drops a node at the depth the pointer picks, and a box inside a pinned header follows its scrolled state.

## 0.2.0-preview.69

*November 18, 2026* · [What to change](Upgrading#to-020-preview69) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.69)

A web edit reaches the screen in under a second, a query answers as .NET's does, and the tree a page builds is one instance per position in the browser and on the server. The components eQuantic Space asked for ship: a tree, sortable lists, a table whose columns reorder and resize, and a context menu. A theme styles every component through its own slot, and a subtree takes a theme of its own.

## 0.2.0-preview.68

*November 10, 2026* · [What to change](Upgrading#to-020-preview68) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.68)

Two security fixes every app on an earlier preview should take, and a release that grew around them: an app declares its icon once and the SDK writes every favicon, a component is tested without a browser, every script and style the shell writes carries the request's nonce under a Content-Security-Policy set in C#, a page offers a file it made for the person to save, and a web edit reaches the screen without a new MSBuild.

## 0.2.0-preview.67

*November 6, 2026* · [What to change](Upgrading#to-020-preview67) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.67)

A page embeds a payment provider's checkout that offers the device's wallet: a WebFrame hands the embedded document what its page may use, by name. And an app in European Portuguese reads the SDK's components in Portuguese.

## 0.2.0-preview.66

*November 5, 2026* · [What to change](Upgrading#to-020-preview66) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.66)

A page takes files with no JavaScript: a person chooses or drops them, they travel in parts that survive a dropped connection, and a Server Action reads each one as a stream. A theme ships its own faces in nine weights, and a Google Fonts face is fetched by the build. The spreadsheet scrolls both axes, selects and edits as Excel does and is read aloud as a grid. And the code editor folds, navigates, inserts snippets and edits at every caret.

## 0.2.0-preview.65

*October 21, 2026* · [What to change](Upgrading#to-020-preview65) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.65)

A page creates a passkey and signs in with it from C#. A table scrolls Excel's whole sheet on both axes, on the web and on Photon. And the code editor shows the problems in its code and explains what the pointer rests on.

## 0.2.0-preview.64

*October 19, 2026* · [What to change](Upgrading#to-020-preview64) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.64)

The compiler answers as .NET does, or stops the build, where it went quiet before: a page's boundary reads only what crosses, a .NET member, a method group, a package's static or a construction the browser has no answer for stops the build naming it, and object, enum, tuple, decimal and nullable struct members answer as .NET's. Photon keeps an element per position, so a frame builds what changed and a control is found by its position. The spreadsheet's engine has an assembly of its own. A phone opens a link. And an e-mail says which language it is in.

## 0.2.0-preview.63

*October 14, 2026* · [What to change](Upgrading#to-020-preview63) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.63)

A link opens the app on a phone, from the one UrlScheme line that already did it on a Mac, and what an iPhone app declares in C# reaches its Info.plist. A library's code reads the projects it references, a constant included, which 0.2.0-preview.62 refused. A class an app names as .NET names one of its types is a module the page imports. Every member of a queue, a stack, a linked list and a sorted set answers as .NET's or stops the build. And every package's readme shows the samples running.

## 0.2.0-preview.62

*October 13, 2026* · [What to change](Upgrading#to-020-preview62) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.62)

A phone takes text: its keyboard opens on the field you already have, the screen makes room for it, and a keyboard attached to the phone copies and pastes through the system clipboard. An Android app keeps its screen when it comes back, turns without crashing, closes what is open on back and shows a camera preview. An iOS app launches when it is built with the iOS 27 SDK, and its capabilities call back on a device. A page uses the types of another project of its solution, with nothing but the ProjectReference. An app builds whatever its folders, its name and its title hold, since no program the SDKs start goes through a shell. The embedded bun is 1.4.3. And more of the C# a page runs in the browser answers what .NET answers: a date and a time span read and written in the page's culture, a text's case, a string split and searched, LINQ's overloads, a value converted, and a queue, a stack and a sorted set.

## 0.2.0-preview.61

*October 11, 2026* · [What to change](Upgrading#to-020-preview61) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.61)

A component hears the server: it subscribes to a typed topic, any code on the server publishes to it, and the payload arrives as the C# type it was, over one connection per page. A page requires its authorization, and a Server Action refuses a request another site's page sends. A layout follows the box it lands in, type follows the window, and a control shows its press and its focus on every target, with a 24dp floor under a pointer. The code editor completes as a word is typed. An edit under dotnet watch reaches the browser, and the page keeps its state. A number and a date print in the page's culture, from the format data .NET itself holds. The server's realizer, its browser twin and Photon draw one tree alike in more places, and Photon takes the pointer where it draws. And much more of the C# a page runs in the browser answers what .NET answers: classes, records and structs built and copied as C# builds and copies them, nested classes and an app's exception classes, lists, sets, dictionaries and indexers, dates, null-conditionals, null arguments and names.

## 0.2.0-preview.60

*October 4, 2026* · [What to change](Upgrading#to-020-preview60) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.60)

A page's server data reaches the browser by itself: the build derives what a render carries, so a field, an auto-property and a captured primary-constructor parameter all hydrate, and a service crosses as what the page reads of it, never whole. A hover moves a box and changes its shadow, on the web and on Photon. A route's title reaches the document, and two pages of one name each serve their own route. On Photon a radio, a tab, a menu item, an option and a navigation destination reach the native semantics tree as their own roles, where each was a button. Much more of the C# a page runs in the browser answers what .NET answers: dictionaries, LINQ over any sequence, strings and their searches, enums, exceptions and their catch clauses, hashes, Guids, dates, constants, patterns, loops and deconstruction. And a source map leads a statement inside a lambda, an initializer or an out parameter's body back to its own line.

## 0.2.0-preview.59

*September 27, 2026* · [What to change](Upgrading#to-020-preview59) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.59)

The code editor compares two texts: CodeDiff shows what differs between two versions, side by side or inline, from two texts or one file of a patch, on the web and on Photon from the same C#. More of the C# a page runs in the browser answers what .NET answers: a number printed through its format specifier, a bool read from text, List.Remove, a date's fractional Add*, a record member's starting value, a class's default interface members, and the scope of a variable an expression declares. And the default theme's dark palette clears APCA contrast.

## 0.2.0-preview.58

*September 26, 2026* · [What to change](Upgrading#to-020-preview58) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.58)

The C# a page runs in the browser answers what .NET answers, where it used to answer what JavaScript does: a number's text in both directions, a division by zero, a nullable's operators, a float's precision, a value's default, a dictionary's miss. The code editor gets an engine of its own and takes its input the way each platform gives it. And a published app stops shipping its C# inside its source maps.

## 0.2.0-preview.57

*September 22, 2026* · [What to change](Upgrading#to-020-preview57) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.57)

A component can be written over a base of your own, and a component the page composes can load its own server data. Both were promised and neither held: the first compiled clean and died in the browser, the second drew the right value on the server and blanked it on hydration.

## 0.2.0-preview.56

*September 20, 2026* · [What to change](Upgrading#to-020-preview56) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.56)

Accessibility that speaks: a region announces what changed, a progress bar says how far along it is, and a link on Photon is reachable by Tab, by Enter and by a screen reader's activate. And no member survives here to keep an old shape alive.

## 0.2.0-preview.55

*September 18, 2026* · [What to change](Upgrading#to-020-preview55) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.55)

Every dispatch over the vocabulary answers to a compiler now, a wrapped text stops running off the edge of a native row, and a slider finally says what it holds.

## 0.2.0-preview.54

*September 15, 2026* · [What to change](Upgrading#to-020-preview54) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.54)

Geometry has one home, a painter takes the box it was given, and the suite that proves all of it runs on three operating systems for the first time.

## 0.2.0-preview.53

*September 14, 2026* · [What to change](Upgrading#to-020-preview53) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.53)

**Nothing breaks.** No API moved, nothing was renamed, and the one source change is inside the native layout track, where the only caller is this solution.

## 0.2.0-preview.52

*September 13, 2026* · [What to change](Upgrading#to-020-preview52) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.52)

**Nothing breaks.** One fix, reported against `.51` by a site running it, in the one place a reader notices immediately and a test suite does not: a link into the middle of a long page, opened cold.

## 0.2.0-preview.51

*September 13, 2026* · [What to change](Upgrading#to-020-preview51) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.51)

This release was written almost entirely from **two real apps adopting the SDK** — the eQuantic Code IDE on the native track and the eQuantic site on the web one. That shows in its shape: most of what follows is a contract this SDK documented and did not honour, now honoured. A handful of things look different under code that still compiles, and a compiler cannot help you with those, so each one says how to find it.

## 0.2.0-preview.50

*September 6, 2026* · [What to change](Upgrading#to-020-preview50) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.50)

After .49, which was the largest deletion this project has made, this one is mostly new surface: a chart library that renders from one piece of C# on every target, and a Windows shell. Nothing was removed and nothing was renamed.

## 0.2.0-preview.49

*September 5, 2026* · [What to change](Upgrading#to-020-preview49) · [Full notes](https://github.com/eQuantic/equantic-ui/releases/tag/v0.2.0-preview.49)

This release breaks contracts on purpose. The SDK is in preview, its consumers are known, and the moment to fix what is wrong is now rather than after a 1.0 has to carry it. Three real apps adopted 0.2.0-preview.48 the same day it shipped and migrated in under an hour each; the cases below are theirs, not invented.

## 0.2.0-preview.48

*September 4, 2026* · [What to change](Upgrading#to-020-preview48) · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.47...v0.2.0-preview.48)

Changed:

- The pre-write-once component model is gone, on both sides of the compiler ([#77](https://github.com/eQuantic/equantic-ui/issues/77)).
- The vocabulary stops speaking the web's language ([#81](https://github.com/eQuantic/equantic-ui/issues/81)).

## 0.2.0-preview.47

*September 4, 2026* · [What to change](Upgrading#to-020-preview47) · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.46...v0.2.0-preview.47)

New:

- A Photon app you can actually ship — the bundle comes from `dotnet publish` ([#75](https://github.com/eQuantic/equantic-ui/issues/75)).
- The deep link arrives, and an app can ask a person for a file ([#76](https://github.com/eQuantic/equantic-ui/issues/76)).

Faster:

- An icon pack ships the glyphs an app names, not all 16,284 ([#74](https://github.com/eQuantic/equantic-ui/issues/74)).

## 0.2.0-preview.46

*September 3, 2026* · [What to change](Upgrading#to-020-preview46) · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.45...v0.2.0-preview.46)

New:

- Consent before cookies — IConsent, the CookieConsent card, and a GTM that waits ([#58](https://github.com/eQuantic/equantic-ui/issues/58)).
- [ServerOnly] on a class — the type never crosses, so no module ([#60](https://github.com/eQuantic/equantic-ui/issues/60)).
- Factory tails for layout — width/height on the containers, role on Pressable ([#61](https://github.com/eQuantic/equantic-ui/issues/61)).
- A component takes an icon, not the curated enum — plus three settings-control tails ([#65](https://github.com/eQuantic/equantic-ui/issues/65)).
- A signature that can ship — entitlements in C#, and a runtime the SDK speaks for ([#66](https://github.com/eQuantic/equantic-ui/issues/66)).
- IUiDispatcher — state from a worker thread stops racing the thread that draws ([#64](https://github.com/eQuantic/equantic-ui/issues/64)).
- W2 — curves that mean something, transitions honoured natively, and a frame clock ([#69](https://github.com/eQuantic/equantic-ui/issues/69)).
- W3 — a component draws its own pixels, and the pointer arrives in its coordinates ([#70](https://github.com/eQuantic/equantic-ui/issues/70)).
- Bookmark — a named place in a screen that a link can reach ([#72](https://github.com/eQuantic/equantic-ui/issues/72)).

## 0.2.0-preview.45

*September 1, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.44...v0.2.0-preview.45)

New:

- The email realizer — tables, inline styles, literal colors (Track M) ([#48](https://github.com/eQuantic/equantic-ui/issues/48)).
- FillAnnularSector — the W1 ring-slice primitive, consumer-proven ([#53](https://github.com/eQuantic/equantic-ui/issues/53)).
- The declarative surface can state semantics — factory tails for a11y ([#55](https://github.com/eQuantic/equantic-ui/issues/55)).

Fixed:

- The SizeValue twin carries windowMinus ([#49](https://github.com/eQuantic/equantic-ui/issues/49)).
- A foreign record keeps the boundary typed — structurally ([#50](https://github.com/eQuantic/equantic-ui/issues/50)).
- The bundle is the payload — RID allowlist, rebuilt not accreted, signed or failed ([#56](https://github.com/eQuantic/equantic-ui/issues/56)).

## 0.2.0-preview.44

*August 25, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.43...v0.2.0-preview.44)

Fixed:

- The 404 fallback hands over its payload like the mapped route does ([#41](https://github.com/eQuantic/equantic-ui/issues/41)).
- A record's statics reach its twin, and its consts stay out of its value ([#43](https://github.com/eQuantic/equantic-ui/issues/43)).
- Record discovery knows every shape Emit writes, and defaults come from the symbol ([#45](https://github.com/eQuantic/equantic-ui/issues/45)).
- A plain class carries its operators into the twin ([#46](https://github.com/eQuantic/equantic-ui/issues/46)).

## 0.2.0-preview.43

*August 24, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.42...v0.2.0-preview.43)

New:

- A transparent layout node is not a hit target ([#34](https://github.com/eQuantic/equantic-ui/issues/34)).
- The window, less an inset — the cap no constant can express, and the default that needs none ([#37](https://github.com/eQuantic/equantic-ui/issues/37)).

Fixed:

- Async that never ran — a lost `async`, an untranslated `Task.Yield`, and three more the sweep found ([#35](https://github.com/eQuantic/equantic-ui/issues/35)).
- The client stops making the page worse than the server made it ([#38](https://github.com/eQuantic/equantic-ui/issues/38)).

## 0.2.0-preview.42

*August 23, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.41...v0.2.0-preview.42)

- Unblocks the site, which had been on preview.40 with a four-file workaround since .41 refused to build it.
- - EQ1005 stopped refusing what was never a collision: a partial class split across files, and one generated type collected from two obj configurations. Where eqc genuinely cannot merge declarations it warns (EQ1006) instead of stopping. - The unscoped generated-sources fallback stopped handing Roslyn the same file twice. - System.IO in a client component moved to EQ2112; EQ2101 had been two unrelated errors, each with its own green test, because they never met in one compilation. - Floating chrome outranks pinned chrome, so a header and a rail no longer tie. - A paragraph built from runs stopped being read as empty in four places across the three targets — a styled paragraph reaching screen readers as absent, a control with no accessible name, a lost hard break, and tooltips sharing one id. - A wrapper carries the child's whole width contract.

## 0.2.0-preview.41

*August 23, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.40...v0.2.0-preview.41)

New:

- The three pickers — and the typed row is the field, not an escape ([#17](https://github.com/eQuantic/equantic-ui/issues/17)).

Fixed:

- Out of range fails where .NET fails — Substring and a missing dictionary key ([#18](https://github.com/eQuantic/equantic-ui/issues/18)).
- The emitted TypeScript says what the runtime actually hands over ([#20](https://github.com/eQuantic/equantic-ui/issues/20)).
- Two types of one name are a build error, not a file that overwrites the other ([#19](https://github.com/eQuantic/equantic-ui/issues/19)).
- A Positioned from a stateless component is placed, not laid out in flow ([#22](https://github.com/eQuantic/equantic-ui/issues/22)).
- Navigate(href) leaves the site when the href names another origin ([#21](https://github.com/eQuantic/equantic-ui/issues/21)).
- A compat property crosses the typed boundary the way a field does ([#23](https://github.com/eQuantic/equantic-ui/issues/23)).

## 0.2.0-preview.40

*August 22, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.39...v0.2.0-preview.40)

New:

- A month at a time — the Calendar over the grid vocabulary ([#12](https://github.com/eQuantic/equantic-ui/issues/12)).

Fixed:

- A 404 in a prefixed language is a 404, not a redirect to itself ([#10](https://github.com/eQuantic/equantic-ui/issues/10)).
- A text entry sat at the top of its box, and autofill painted over it ([#11](https://github.com/eQuantic/equantic-ui/issues/11)).
- A nullable compat value compared is an answer, not a throw ([#15](https://github.com/eQuantic/equantic-ui/issues/15)).

Faster:

- The semantic model is asked once per node, and a harness that says so ([#13](https://github.com/eQuantic/equantic-ui/issues/13)).

## 0.2.0-preview.39

*August 22, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.38...v0.2.0-preview.39)

New:

- The grid vocabulary — what the date pickers need before they can exist ([#4](https://github.com/eQuantic/equantic-ui/issues/4)).
- What a calendar is called — and why the server has to say it ([#7](https://github.com/eQuantic/equantic-ui/issues/7)).

Fixed:

- A second OrderBy restarts the ordering — and the generator that found it ([#5](https://github.com/eQuantic/equantic-ui/issues/5)).

## 0.2.0-preview.38

*August 22, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.37...v0.2.0-preview.38)

New:

- The element of a foreach converts to the loop variable, from the bound tree.
- Explicit casts go through the one conversion table.
- The typed boundary — server values hydrate by spec, the defensive wraps go.
- The numeric BCL surface as a table — 71 fences down to 6.

Fixed:

- A using declaration disposes its resource.
- A page imports the records its hydration spec names.
- An OrDefault answers the element's default, not null.
- A field with no initializer takes its type's default, enums included.
- Zip stops with the shorter sequence, and a negative count is not an index.

## 0.2.0-preview.37

*August 22, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.36...v0.2.0-preview.37)

New:

- A language switch that fits a crowded header.
- A type's own operators cross — conversions, unary, compound.

Fixed:

- A value on its way into a string converts the way C# converts it.
- A fixed-width integer settles by its type, a float by where it is stored.
- A substatement that became several statements stays inside its construct.
- A component returned as a build's root keeps its state.
- Switching language brings the words with the address.

## 0.2.0-preview.36

*August 22, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.35...v0.2.0-preview.36)

New:

- The Int64 surface and CompareTo translate — and the coverage instruments actually ship.
- LINQ query syntax lowers onto the method-syntax strategies.
- A single writer decides the parentheses, so ?? stops shipping a SyntaxError.
- The language rides the URL, on the platform's own routing.

Fixed:

- Guarded chains speak the same language as plain ones.
- An arrow returning an object literal returns it, and every statement is IR.
- The arrows the writer introduces type their parameters where the file is checked.
- A nullable parameter stays nullable in the generated factory.

## 0.2.0-preview.35

*August 21, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.34...v0.2.0-preview.35)

New:

- The web keeps the §08 hit-slop promise.
- X as T shares the one type test patterns use.
- The transpiler reads C# 13 through 15.
- The primitives' own static surface translates.
- The audited BCL tail translates — Equals, modern LINQ, string and collection QoL.

Fixed:

- A nested Copy class brings its imports with it.
- Drawing nothing means intercepting nothing.
- A string read outside a component reaches the catalog too.
- The app frame stops crushing a clipped section.
- An unbindable call is reported, never guessed.
- Explicit this and a lone semicolon transpile.
- The last name-gates go symbol-first, and every guess-exit reports.

## 0.2.0-preview.34

*August 19, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.33...v0.2.0-preview.34)

New:

- A native app writes the same C# a web app does.

Fixed:

- A stateless page releases what it retained.
- Every page shape releases what it retained.

## 0.2.0-preview.33

*August 18, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.32...v0.2.0-preview.33)

New:

- A component asks for a capability where there is no context.
- A capability leaves the call site, and says so when it is missing.

Fixed:

- A paint the C# names is a value in the mirror too.
- Every route in the dashboard carries the frame.
- A gradient is declared once, for the document.

## 0.2.0-preview.32

*August 18, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.31...v0.2.0-preview.32)

Fixed:

- A local function inside Build survives the crossing.
- A dependency is resolved whichever constructor declares it.
- The invariant culture crosses, and the silent one is named.

## 0.2.0-preview.31

*August 17, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.30...v0.2.0-preview.31)

New:

- Artwork paints a gradient, on both targets.
- Every page says which URL is which language.
- A new project starts from a shape, and the shape says where you are.
- The two-pane shape is a component, not a shell each app rewrites.
- A native project previews too, and the toolbar says which it is.
- The preview's state survives the recompile.
- A Photon frame in the preview, rendered by the engine itself.
- Time, as something a component can subscribe to.
- The Photon frame is clickable — a hit map of C# spans.

Fixed:

- Publish with the vsce that exists, and stop NuGet tripping over a missing folder.
- The extension's tag stops entering the framework's release pipeline.
- The handoff's B2 numbers, and a type test that was a null check.
- The rail had the bar's numbers, and the edge three shells drew for it.
- Five confirmed handoff gaps — the pointer contract and the labelled graphic.
- Every scaffolded shell imports what it names.
- The template guard asks the SDK instead of assuming it.

## 0.2.0-preview.30

*August 14, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.29...v0.2.0-preview.30)

New:

- A screen renders from the buffer you are typing in — Track E opens.
- Click a pixel, land on the C# that built it.
- The inspector answers for the node you clicked, not for its type.
- Change a property in the panel, and the C# says so.
- The editor understands the whole screen, not just the file it is previewing.
- The preview says what you are pointing at.
- The preview's chrome is the editor's, not a drawing of it.
- Insert a component into a declarative children list.
- Move and remove a child, which is what makes insert useful.
- The canvas acts — drag to reorder, and a + where the pointer is.
- A node can leave its container for another list.
- The canvas marks where a component could go, and offers the app's own.
- A BoxStyle is a sheet of rows, not a line of C# in a cell.
- A closed set is a select, whatever the type says.
- A pile is not a row — the Stack stops being described as one.
- Duplicate a node, and drive the whole thing from the keyboard.
- The screen as a list, beside the screen as a picture.
- A toolbar of its own, and a format the framework can actually name.

Fixed:

- The SDKs ship the tool they run.
- Three reasons a real screen would not run in the preview.
- Inspect selects without touching the form, and the preview paints its own background.
- The preview opens again — and a failed open leaves no trace.
- The panel names the node you clicked, and lets you walk into it.
- The second property of a `new` node, and two more from the review.
- The panel follows the node when an edit changes its length.
- The palette stopped naming every component after its surface.
- Packing an SDK restores the tool project it builds.
- The eqc tool project needed the same restore.

## 0.2.0-preview.29

*August 14, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.28...v0.2.0-preview.29)

New:

- Two cultures in one window — Track L's M3.
- A form is a model, not a component — Phase 4's first slice.
- The form surface, and a form that changes shape as it is filled.
- A .svg file becomes data, once, away from any screen.
- Point at a .svg, and both targets draw it.
- The model already said Required — Phase 4's last slice.
- A check's state is an attribute, never its name.
- The tooltip reaches the keyboard, and says what it is.
- Escape hides a revealed tooltip, and the focus stays put.
- A trigger says whether it is open.
- The dialog says its name, and Enter on reflex cancels.
- A tab is picked, not checked.
- EQuantic.UI.Gtm — one call installs the container, pages never learn its name.
- Every response says who powers it.
- The keyboard's highlight is stated, not merely painted.
- VoiceOver reads an iPhone screen — the iOS half of the accessibility bridge.
- TalkBack reads an Android screen — the bridge's other half, and the ranking closes.
- The shell follows the window — NavigationRail, and the first adaptive screen.

Fixed:

- Five silent gaps a form walked into.

## 0.2.0-preview.28

*August 13, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.27...v0.2.0-preview.28)

New:

- The template is born localized — Track L's M4.
- The type scale grows a slant axis — italic, on both targets.
- A vector takes an aspect of its own, and a mermaid edge curves.
- Photon draws a sentence run by run — emphasis, code and inline links.
- A box with a decided height hands it to its child.

Fixed:

- The web realizer carries a Flexible's basis, and a clipped Text is a block.

## 0.2.0-preview.27

*August 13, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.26...v0.2.0-preview.27)

New:

- The console's diagram tab carries the wiki's architecture flowchart.
- The SDK localizes its own chrome — resx behind SdkStrings, in every app's catalog.
- Switching language re-renders the page, never reloads it.
- A format specifier survives the trip — the D7 subset, cross-pinned against real .NET.

Fixed:

- Arrowheads sit ON the line, label chips get a gap that fits them.
- An anchored panel measures its content, and a menu item is one line.
- Target-typed `new(…)` reaches the .NET compat types.

## 0.2.0-preview.26

*August 12, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.25...v0.2.0-preview.26)

New:

- A page speaks resx on the web — one culture, end to end.
- The overlay hands its child the viewport, and the icon set learns Menu.
- The console fits a phone — compact shell, drawer nav, stacking header.
- Markdown speaks the design system — one parser, every side.
- The console shows markdown living in the theme.
- Mermaid is drawn by the design system — a diagram is just more UI.
- The console draws its own diagrams.

Fixed:

- The console sample centers its search and adapts its grids.
- Every declarator survives, and the emitter learns array and record spellings.

## 0.2.0-preview.25

*August 12, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.24...v0.2.0-preview.25)

- The line-number gutter stays where it is. The numbers are a column of their own, beside the sideways scroll and inside the vertical one, so they travel down the file with the code and stay put as it slides across.
- Two arrangements were tried before this one and both were wrong in the same way. Inside the scroll, the numbers left with the code and a reader lost the number of the line they were reading. Overlaid on top of it, the code slid UNDER an opaque column and real characters disappeared.
- Beside it, both stay true and neither compensates for the other, and the price is the metrics contract: `ContentLeft` is the code's own left padding, not gutter + padding. Column zero is where the caret, the selection band and every decoration start counting, so moving its origin moved all three at once — which is why it is one property and not three, and why this waited for a deliberate change rather than a tweak. The code lands where it always did; only the digits move.
- The gap between the numbers and the code belongs to the gutter now. Left to the code's own padding it worked until you scrolled: padding inside the scroll slides away, and the digits ended up touching the first character of every line.

## 0.2.0-preview.24

*August 12, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.23...v0.2.0-preview.24)

- An accessibility release, and a pointer that finally tells the truth about what is touching it.
- A DIALOG OWNS THE KEYBOARD, and gives it back when it leaves. A modal, open Overlay carries the dialog semantics on both realizers, and the container is itself the initial-focus fallback when a sheet has nothing focusable. The client controller reconciles focus traps at the moment the shortcut set commits: a layer that appeared records its invoker and takes focus after the next frame; Tab cycles inside with a guard pulling back whatever escapes by another route; and a layer that stopped being marked — removed, closed keep-mounted, or reparented for its exit animation — restores focus to the invoker. Dialog, Drawer and BottomSheet inherit it through Overlay. Toast never traps, because it is the non-modal layer and trapping there would be a bug rather than an oversight.
- A RADIO GROUP IS ONE TAB STOP. It rendered N independent pressables — N tab stops, no arrows, no radio semantics — while its own sibling SegmentedControl already rode the right mechanism. The arrow map became role-aware on the way: a slider's vertical axis is VALUE and a radio group's is READING ORDER. A text field states its name, and its error reaches assistive tech.
- BUTTONS LEARN TO HOVER, from one derived token on both targets: the midpoint of Base → Pressed, never a sixth slot in the palette. Two rules forced realizer work — hover never fires on touch, so every :hover rule sits behind a hover-capable media query that wraps the rule and never the hash; and pressed beats hover.
- A FINGER NEVER HOVERS. Pointer events carry the kind that produced them, per event rather than per host, because an iPad gains a trackpad and an Android gains a mouse. Hover used to latch on macOS too: the window heard the mouse move and never heard it leave.
- THE WINDOW LEARNS THE MACHINE'S LANGUAGE before it paints. A GUI process launched outside a terminal has no LANG, so .NET sat invariant on a pt-BR machine; the shells now resolve the platform's own answer — the UI culture and the format culture as the pair they are — and apply it before the first realize. And the SDK's own strings speak from one place, as properties rather than constants, so nothing inlines the build's language into a call site.
- Double-click fires (the DOM spells it dblclick, and the mirror lowercased its way past that), and a submit handler keeps the page.
- **Caught on the way out**: the TypeScript typecheck was red while vitest was green, because vitest does not typecheck. A scroll-linked declaration was stored untagged and read as part of the resting style, two specs passed a failure message to an assertion that takes one argument, and a role was typed as a string against a union that had just gained members.

## 0.2.0-preview.23

*August 12, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.22...v0.2.0-preview.23)

- A hovered link arrives warm. 172ms → 28ms to the first DOM patch on a large document, and no request at all when the click lands. Three things had to be true and two were quietly false: the router has warmed routes on hover since it was written and NOTHING in the framework ever marked a link for it, so the seam was dead code; and the navigation endpoint answered by running the whole SSR render and throwing the HTML away, which is affordable once per navigation and not at all once per hovered link. The third was found by measuring rather than assuming — the warmed navigation came out SLOWER than the cold one, because the hover stored the payload under a string and the click looked it up with a URL object.
- Elevation decides what is on top, not only how deep the shadow is. Levels 1–5 are the content plane; pinned chrome sits above all of it, on a plane of its own. Sticky gains no `ZIndex` and never will: a z-index is CSS vocabulary, and an author who has to pick one is being asked to know what every other part of the page chose. Photon needs none of it — paint order IS child order there — so this is the web realizer keeping a promise native makes for free.
- `Link.KeepsPosition` keeps the reader where they are. Arriving at the top is right for a link that takes you somewhere else and wrong for one that swaps a panel beside a list you were half-way down; a documentation sidebar reads the jump as a page reload even though nothing reloaded.
- Two guards learned something in the making of this one. The wiki's version marks had migrated to a new spelling underneath their checker, which went on passing having matched nothing — it reads both now, and counts what it compared. And a deferred callback that tested for a document when it was SCHEDULED rather than when it RAN threw where nothing could catch it: green locally, red in CI.

## 0.2.0-preview.22

*August 11, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.21...v0.2.0-preview.22)

- An unset value-typed property is ZERO on the client, not undefined. A C# field of a value type is zero whether or not anyone wrote `= 0`; on the client it was undefined, and reads survived by luck for as long as they were tests — `undefined > 0` is false, which is what 0 would have said — until the first arithmetic turned it into NaN. `Math.max(width, undefined)` reached the stylesheet as `width:NaNpx`, a rule the CSS parser drops whole. It only ever showed on client-rendered pages, because the server computes the same property in C# where it was 0 all along. 64 properties across 32 transpiled components were undefined until now.
- Arrow keys bring the caret back into view. Two things had to be right and both were subtle: WHICH element (every keystroke rebuilds the tree, so the surface the handler ran on is detached, and scrollIntoView on a detached caret succeeds in silence — it resolves by path now), and WHEN (the render flushes on an animation frame, and it also waits on a timeout, because a hidden tab stops delivering frames while the render happens anyway).
- The wiki now documents the editor's single coordinate space, the client-navigation payload, and the two defaults C# gives you that JavaScript does not.
- Still open, and named in the docs: the line-number gutter does not stay put while the code scrolls sideways. Pinning it needs the gutter out of the scrolled content, which means ContentLeft stops including the gutter width — for the caret, the selection and every decoration at once.

## 0.2.0-preview.21

*August 11, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.20...v0.2.0-preview.21)

- The code editor's marks live in the code's coordinate space. The caret and the selection are painted against the surface that holds them, and the block scrolled inside it — so scrolling a long line sideways moved the text and left the caret behind, and a pointer was read at the column it would have hit had nothing scrolled. The viewport moved outside the surface, which makes every one of those sums true by construction. Long lines scroll at all now (content is the viewport's width, never less than the longest line), and the active line's wash reaches the end of it.
- Six from the preview.20 report:
- - A primary-constructor parameter stays qualified inside a lambda. It emitted bare, which compiles, renders, and throws a ReferenceError whenever the callback fires — far from the cause. - GetService<T> keeps the type it was asked for on the write-once ComponentContext. - InView observes: the marker moved off a boxless display:contents wrapper, and the commit waits for the DOM the pass produced instead of running while the tree is still a value. - A vendor prefix shares its atomic class with the standard property. Alone in a rule, -webkit-backdrop-filter was dropped whole and the class did nothing. - A client navigation reconstitutes the page: it asks the target route for the page's server data and metadata, so a link no longer lands in the empty state with the previous page's canonical. - Stack cells cannot grow past the stack, which is what killed the scrollbar under a scroller.
- **Also**: the embedded Bun is pinned by version and SHA-256 and checked on every run, and the wiki's version marks are verified against real tags in CI.

## 0.2.0-preview.20

*August 11, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.19...v0.2.0-preview.20)

New:

- A component can know when it is on screen.

## 0.2.0-preview.19

*August 11, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.18...v0.2.0-preview.19)

Fixed:

- A positioned child that fills spans its stack.

## 0.2.0-preview.18

*August 11, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.17...v0.2.0-preview.18)

New:

- A corner badge lands in the corner, and a nested component finds its capability.

## 0.2.0-preview.17

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.16...v0.2.0-preview.17)

Fixed:

- The Primitives value types a page can name resolve in the runtime.
- Every concise body declares the pattern variables it binds.

## 0.2.0-preview.16

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.15...v0.2.0-preview.16)

New:

- An overlay can be drawn where it stands.

## 0.2.0-preview.15

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.14...v0.2.0-preview.15)

New:

- A text run can be a different size from the prose around it.
- A subtree can be drawn as if it were hovered, pressed or focused.

Fixed:

- A pattern variable is declared wherever it is bound.
- Params, an enum's name, and a dictionary's own keys.

## 0.2.0-preview.14

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.13...v0.2.0-preview.14)

Fixed:

- A page reading its route finds RouteValues in the runtime.
- A private helper called Render is a helper, not the build method.

## 0.2.0-preview.13

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.12...v0.2.0-preview.13)

New:

- A matched route with nothing behind it can answer 404.
- A link can live inside a sentence.
- A page reads its own route without knowing the web.
- A component owns the moment it enters the tree, and the moment it leaves.
- A page that asks for a camera still renders on the server.
- A row states its alignment without an object initializer.
- A page's route can be declared beside every other endpoint.
- A box can draw a border on some of its edges.

Changed:

- Href becomes Destination — the abstract layer speaks no target's language.

Fixed:

- A page describes itself from what it loaded, not from what it knew before.
- A page is built from the request's services, not the application's.

## 0.2.0-preview.12

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.11...v0.2.0-preview.12)

Fixed:

- The theme toggle reads the mode the page is actually painting.

## 0.2.0-preview.11

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.10...v0.2.0-preview.11)

New:

- The theme remembers itself, without a round trip.
- The theme cookie is configurable, including off.

## 0.2.0-preview.10

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.9...v0.2.0-preview.10)

New:

- One storage signature over each platform's own native store.
- The secret store is real on Apple and Android.

Fixed:

- The themed image pair follows the declared mode, like the palette does.

## 0.2.0-preview.9

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.8...v0.2.0-preview.9)

Fixed:

- Every type role has a rule, and a declared theme mode reaches the paint.
- App-wide metadata is a default a page can override, not a duplicate.

## 0.2.0-preview.8

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.7...v0.2.0-preview.8)

Fixed:

- The CodeEditor adopts fresh configuration when the reconciler retains it.

## 0.2.0-preview.7

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.6...v0.2.0-preview.7)

New:

- Material Symbols, an app-settable code face, and no theme guess in SSR.

## 0.2.0-preview.6

*August 10, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.5...v0.2.0-preview.6)

New:

- Flex children keep their weight inside a wrapping container.

Fixed:

- Averaging decimals divides a number, not a sentence.

## 0.2.0-preview.5

*August 9, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.4...v0.2.0-preview.5)

Fixed:

- Decimal arithmetic adds, in both the LINQ and the shorthand form.

## 0.2.0-preview.4

*August 9, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.3...v0.2.0-preview.4)

Fixed:

- A custom numeric format reaches the browser as a number, not a float.
- Plain-JavaScript mode reaches records too.

## 0.2.0-preview.3

*August 9, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.2...v0.2.0-preview.3)

New:

- DotBadge — the last static the factory surface had swallowed.
- An app's own components join the declarative surface.

## 0.2.0-preview.2

*August 9, 2026* · [Commits](https://github.com/eQuantic/equantic-ui/compare/v0.2.0-preview.1...v0.2.0-preview.2)

- **Authoring**: the declarative factory surface (no `new`), injected by the SDK along with the write-once component aliases.
- **Resilience**: a component's failure is contained to its own subtree on every target — a page renders around it instead of becoming a 500 or a white screen.
- **Compiler**: eqc reports the C# errors it already knew about, and understands `field` and init accessors, so a type's contract can live where it is written.
- **Editor**: a caret you can see, on a grid every half of the editor agrees on.

## 0.2.0-preview.1

*August 8, 2026* · [Source](https://github.com/eQuantic/equantic-ui/tree/v0.2.0-preview.1)

The first preview of the 0.2.0 line.
