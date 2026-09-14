# Code Editor

> 🌐 This page in: English · **[Português](CodeEditor-pt-BR)**

The SDK ships the **model of a code editor**, not just a syntax-highlighted box: a document made of
lines, an incremental highlighter, an undo history that thinks in words, and a controller whose
methods are the commands an IDE puts on its menus. Everything on this page lives in
`eQuantic.UI.Primitives`, pure logic with zero dependencies and **no pixels**, which is what lets an
app built on it unit-test its own editing commands without a screen, and what lets the same editor
run as GPU pixels on native and as DOM on the web.

> **Why a model layer at all?** Because "an editor" is 90% arithmetic: which column a caret lands
> on after ↓ through a short line, what Backspace does inside indentation, which brace matches
> which. Wire that into a control and it can only be tested by clicking. Keep it here and it is
> tested by asserting.

---

## One grid, and a caret you can see

The caret and the selection band are placed by arithmetic (`contentTop + line × lineHeight`,
`contentLeft + column × columnWidth`), which only works while EVERY part of the editor agrees on
those numbers. Three rules keep them agreeing, each of them a bug that shipped once:

- **One measurement.** `CodeEditor` measures the grid and hands it to `CodeBlock` (`Metrics`), which
  never measures its own. Two measurements drift the moment the two halves are built with contexts
  that differ, and a caret then sits between lines.
- **The marks' ink rides the node** (`CaretColor` / `SelectionColor`), not the realizer. An editor on
  an inverse slab writes with an ink of its own; painted from the page theme, a caret is invisible on
  exactly the surface people type into. Only the blink and the focus gate are stylesheet mechanics:
  500ms per phase, the same the native host blinks from its own clock.
- **Measure with a font CSS can parse.** `FontWeight` lowers to a member name; a canvas given
  `regular 11.5px …` keeps `10px sans-serif` and answers with a proportional advance, silently.


## The pieces

| Type | What it is |
|---|---|
| `CodeDocument` | The text, kept as **lines**. Immutable: every edit returns a new document (that is what undo keeps). |
| `CodePosition` / `CodeRange` | A line+column, and a **directed** pair (anchor → focus) so shift+arrow knows which end it is dragging. |
| `ICodeLanguage` | A line-at-a-time tokenizer with carry-over state, plus the language's `Rules`. |
| `CodeHighlighter` | The colours of a document, kept up to date **incrementally**. |
| `CodeHistory` | Undo/redo that coalesces a run of typing into one step. |
| `CodeEditorController` | Every editing command, on a document and a selection: the editor minus the pixels. |

---

## Documents are lines

```csharp
var document = CodeDocument.FromText(File.ReadAllText(path));   // CRLF, CR and LF all accepted
document.LineCount;                    // 42
document.Line(7);                      // "    public void Run()"
document.OffsetOf(new CodePosition(7, 4));   // ↔ PositionOf(offset)
```

Lines rather than one string because everything an editor does is line-shaped: the gutter numbers
them, the tokenizer colours them one at a time, the caret moves between them, and a keystroke must
not re-copy a megabyte.

One edit primitive, **replace a range with text**, covers insert (empty range), delete (empty
text) and typing over a selection (both):

```csharp
var next = document.Replace(range, "renamed", out var caret);
```

`Clamp` pins any position inside the document, which is why no navigation has to think about the
edges. `LineStart` implements the Home every editor has: the **first non-blank** character, and only
column zero when the caret is already there.

---

## Languages

Included: **C#**, **TypeScript/JavaScript**, **Python**, **JSON**, **XML** (and `.csproj`/`.plist`
with it), and plain text as the fallback that always renders.

```csharp
var language = CodeLanguages.For("cs");          // by name or extension; PlainText when unknown
CodeLanguages.Register("sql", new SqlLanguage()); // an app brings its own dialect
```

A tokenizer reads **one line** and returns the state the next line starts in:

```csharp
int Tokenize(string line, int state, List<CodeToken> into);
```

That shape is what makes re-colouring a keystroke cheap, and it is the only way a construct that
spans lines can work at all: a block comment, a C# verbatim string, a JS template literal, a Python
docstring. Token kinds are a small closed set (`Keyword`, `Type`, `String`, `Number`, `Comment`,
`Operator`, `Punctuation`, `Function`, `Attribute`, `Property`, `Constant`, `Plain`), because a
design system has one palette for code.

Each language also declares its **rules**, and every behaviour is built from them:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    LineComment = "#",                       // ⌘/ ; null = the command does nothing (JSON)
    IndentAfter = [':', '(', '[', '{'],      // what opens a level (Python indents after a colon)
    OutdentOn  = [')', ']', '}'],
    IndentWidth = 4,
    InsertSpaces = true,
};
```

---

## Incremental highlighting

```csharp
var highlighter = new CodeHighlighter(CodeLanguages.CSharp);
var tokens = highlighter.TokensFor(document, line);

// after an edit
int repaintThrough = highlighter.LineChanged(document, line);
```

`LineChanged` re-tokenizes that line and keeps going **only while the ending state keeps coming out
different**, which happens when a block comment or a multi-line string opens or closes, and in no
other case. It returns how far the colours moved, so a caller can repaint just that.

---

## The controller

`CodeEditorController` is the editor's behaviour. An IDE drives it from its own key map, its own
menu or its own language server; the component is only what draws it.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // auto-closes, caret lands inside
editor.InsertNewLine();           // inherits indentation, opens a block, drops the closing brace
editor.Indent();                  // caret → next tab stop; selection → every line
editor.ToggleLineComment();       // ⌘/ adds, or removes when all lines already are
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.FindNext("needle");
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // a refactor: undoes like anything typed
```

### The behaviours you get for free

- **Pairs**: an opening bracket closes itself; typing the closing half over the auto-inserted twin
  steps over it instead of doubling it; deleting the opening half takes the closer with it; a quote
  inside a word stays an apostrophe (`don't`).
- **Indentation**: a new line inherits the current indent and gains a level after `{`; Enter
  between `{}` opens the block and drops the closer to its own line; Backspace in leading whitespace
  removes a whole step; Tab goes to the **next stop**, not a fixed number of spaces.
- **Movement**: a run of ↓ through ragged lines remembers the column it started from; word steps
  stop where a reader would; a plain → collapses a selection to its edge.
- **Undo**: a run of typing is **one** step; moving the caret ends the run; a new edit kills the
  redo branch.

### Events

```csharp
editor.Changed += edit => { /* dirty flag, language server, diff */ };
editor.SelectionChanged += range => { /* status bar: Ln 12, Col 4 */ };
```

`Changed` carries the `CodeEdit`: range, removed text, inserted text, selection on each side. An
IDE subscribes to **edits, not keystrokes**, because a paste and a refactor are edits nobody typed.

---

## Extension points for an IDE

These are contracts the **app** implements; the editor's job is to place what they return.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => ['.'];
    Task<IReadOnlyList<CodeCompletionItem>> CompleteAsync(
        CodeDocument document, CodePosition position, CancellationToken cancellation);
}

public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeFoldProvider    { IReadOnlyList<CodeFold> FoldsFor(CodeDocument document); }
```

Asynchronous because the answer usually crosses a process boundary, and an editor that blocks on it
is an editor that stutters. `IndentationFoldProvider` is the default fold provider: it works for
every language, including the ones nobody wrote a parser for.

Data an app hands in per frame:

| Type | For |
|---|---|
| `CodeDiagnostic` | The squiggle under the code **and** the row in the problems list. One record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). |
| `CodeDecoration` | Any extra mark over a range: search matches, the symbol under the caret, a matching bracket, a diff hunk. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Breakpoints, git status, the statement a debugger stopped on. |

---

## `CodeBlock`: the read-only surface

The model draws through one component. Every line becomes a `Row` of coloured `Text` runs, which is
why it needs no engine support beyond the monospaced face: the same tree renders as GPU pixels and
as DOM.

```csharp
new CodeBlock(source, "csharp")
{
    ShowLineNumbers = true,
    FirstLineNumber = 120,          // a fragment quoted from line 120 says 120
    MaxHeight = 320,                // caps the height and scrolls past it
    ActiveLine = 4,                 // the debugger's current line
    GutterMarkers = [new CodeGutterMarker(4, CodeGutterKind.Breakpoint)],
    Decorations  = [new CodeDecoration(range, CodeDecorationKind.Search)],
    OnGutterPressed = line => ToggleBreakpoint(line),
    OnCopy = () => clipboard.Write(source),
    Caption = "Program.cs",
}
```

| Property | What it is for |
|---|---|
| `Inverse` | A dark slab in BOTH modes: code as a figure in documentation, not a control. |
| `Highlighter` | Reuse one across frames so colouring stays incremental (an editor does; a snippet does not need to). |
| `Size` | The code's own size; the gutter follows it. |
| `Standalone` | Whether the block is the whole component (its own slab, its own viewport) or bare content something outside frames and scrolls. Default true; `CodeEditor` sets it false. |
| `ViewportWidth` | How wide the viewport turned out to be, handed back from layout. The content is never narrower than this and never wider than it needs to be. |

Two rules the component keeps that are easy to get wrong:

- **The gutter is MEASURED, not guessed**: `context.MeasureText(lastNumber + "0", style)`. A file
  with 1000 lines needs a column a file with 10 does not.
- **Long lines scroll sideways, never wrap.** A wrapped line of code has lost the one thing its
  indentation was telling you.

### Measuring is part of the context

`ComponentContext.MeasureText(text, style)` and `MonoAdvance(style)` answer how wide a string WOULD
be, in dp, before it is laid out. Native asks the platform text service; the web asks the browser
through a canvas 2D context using the same font stacks the CSS uses, so both answer with the same
numbers each target will lay the text out with, which is what mapping a click to a column depends on.

## `CodeEditor`: the editable surface

The same drawing, plus the three things that make it an editor: a caret, a selection, and a
keyboard.

```csharp
new CodeEditor(source, "csharp")
{
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

The component owns a `CodeEditorController` and hands it to a `CodeSurface` node. An IDE reaches
for `editor.Editor` to run commands nobody typed (a formatter, a rename, a language server's edit),
and they undo like anything else, because they go through the same primitive.

### One keymap, two surfaces

`CodeKeymap.Handle(editor, key, modifiers, clipboard)` is where a key NAME becomes a command. It is
plain C#, so it transpiles with everything else and both surfaces call the same function: the
macOS host from its `keyDown`, the browser from its `keydown`. Nothing about what ⌥← or ⇧Tab means
is decided in a realizer.

| Key | What it does |
|---|---|
| ←→↑↓ | character / line; `⌥` steps by word, `⌘` goes to the line's edge |
| `⌘↑` `⌘↓` `⌘Home` `⌘End` | the whole document |
| `⇧` + any of them | extends from the anchor |
| Enter | new line, inheriting the indentation (one level more after `{`) |
| Tab / `⇧`Tab | indent / outdent: the selection, or to the next tab stop |
| Backspace / Delete | a character; `⌥` takes the word; leading whitespace goes a whole step |
| `⌘Z` / `⇧⌘Z` | undo / redo, coalescing a run of typing into one thing |
| `⌘A` `⌘C` `⌘X` `⌘V` | select all, copy, cut, paste; copy with no selection takes the line |
| `⌘/` | toggle line comment (nothing in a language that has none) |
| Escape | LEAVES the editor; one that traps Escape is one you cannot get out of |

Typed characters do not go through the keymap: what a keystroke produces is the platform's business
(a dead key, an input method, "á" from three events), so text arrives as a string and goes to
`Type`, where auto-closing pairs and the step-over-the-closer rule live.

### Geometry is arithmetic

The face is monospaced, so a (line, column) IS
`(contentTop + line × lineHeight, contentLeft + column × columnWidth)`, and a caret repaints on
every keystroke without measuring anything or re-laying-out. Both realizers use the same numbers,
and `CodeBlock.MetricsFor` is the single place they come from; two independent calculations would
drift by a pixel and then by a character.

A selection is one BAND PER LINE, never one rectangle over the range: a single rectangle would
cover the indentation of lines the range never touched.

### One coordinate space

*Since **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

The marks are drawn against the SURFACE that holds them, so nothing may scroll inside it. The
viewport lives OUTSIDE `CodeSurface` (the editor builds it), and the surface travels with the code:

```
Box (the slab, clipped)
 └ ScrollView (vertical, when MaxHeight caps it)
    └ ScrollView (horizontal)
       └ CodeSurface          ← moves with the code, so the marks do
          └ CodeBlock         ← Standalone = false: bare content, no slab, no viewport
```

Getting this wrong is not subtle once you look for it, and is invisible until you do: a block that
scrolls INSIDE the surface puts the code in one space and the caret in another. Scroll a long line
sideways and the text travels while the caret stays behind; click, and the column is read as though
nothing had scrolled. Putting the viewport outside makes every one of those sums true by
construction: there is nothing left to keep in sync.

Two consequences worth stating, because each was a bug:

- **The content is the VIEWPORT's width, never less than the longest line.** Filling alone is why
  the sideways scroll never scrolled: a scroll view whose content is exactly its own size has
  nothing to move. Sizing to the code alone is the opposite mistake: a click in the empty space to
  the right of a short line would land on nothing.
- **The width comes back FROM layout** (`ViewportWidth`), the way the height already did. The two
  targets disagree about what filling means inside a sideways scroll view (a page resolves 100%
  against the scroller, Photon measures the content unbounded on the scroll axis), and a reported
  number is the one arithmetic both realizers agree on.

### The caret comes back into view

*Since **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Arrowing off the edge of a long line, or down past the last visible one, used to leave the caret
where the arithmetic put it: outside the box. Two things have to be right, and each is easy to get
wrong in a way that looks implemented:

- **Which element.** Every keystroke rebuilds the tree, so the surface the handler ran on is
  detached by the time anything runs afterwards, and `scrollIntoView` on a detached caret succeeds
  in silence. The surface carries its path (`data-eq-code`), and the reveal resolves through it.
- **When.** The render flushes on an animation frame, so a microtask finds a caret that has not
  moved yet and correctly decides it is already on screen. It waits for the frame after the flush,
  and ALSO for a timeout, the same pair the render scheduler keeps, because a hidden or throttled
  tab stops delivering frames and the render happens anyway.

### The gutter stays where it is

*Since **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

The numbers are a column of their own, BESIDE the sideways scroll and inside the vertical one: they
travel down the file with the code and stay put as it slides across.

Two other arrangements were tried first and both were wrong in the same way. Inside the scroll, the
numbers left with the code and a reader lost the number of the line they were reading. Overlaid on
top of it, the code slid UNDER an opaque column and real characters disappeared: `using` became
`eQuantic.UI.Core;`, which looks like a rendering bug and is actually a layering one.

Beside it, both stay true and neither compensates for the other. The price is stated in the metrics:

```
ContentLeft  =  the code's own left padding          ← where column 0 begins
             ≠  gutter + padding                      ← what it used to be
```

That one line is why this took a deliberate change rather than a tweak. Column zero is where the
caret, the selection band and every decoration start counting, so moving its origin moves all three
at once, which is exactly why it is one property and not three, and why they could all be moved in
one edit. The GAP between the numbers and the code belongs to the gutter now, not to the code:
padding inside the scroll slides away, and the digits ended up touching the first character.

## Finding, matching, and files too long to build

### Find

`⌘F` opens a bar over the top-right corner, over and not above: code that jumps when you open find
has lost the line you were looking at. Every match is washed and the CURRENT one is outlined,
because "next match" that moves something invisible has told you nothing. Enter and the chevrons
step through; the count reads `3/17`.

An IDE with its own find UI skips all of it and sets `Search` / `SearchMatchCase` directly.

### Brackets

`MatchBrackets` (on by default) outlines the bracket the caret is against and the one it pairs with.
A caret sits BETWEEN characters, so it belongs to the bracket on either side of it, and the one
BEHIND wins: having just typed `)`, that is the one you mean.

Both marks are `CodeDecorationKind.Outline`, not a wash: a wash would hide the character the mark is
pointing at.

### Decorations are ranges

A decoration is a RANGE, and it draws as one rectangle per line it spans, the same arithmetic the
selection band uses.

| Kind | What it draws |
|---|---|
| `Highlight` | a background wash: a search match, a symbol under the caret |
| `Outline` | a box around the range: a matching bracket |
| `Squiggle` | a rule under it: a diagnostic |
| `Strike` | a rule through it: deleted in a diff, unreachable code |

On an `Inverse` slab every one of them takes the DARK half of its colour, for the same reason the
tokens do: a light-mode token over dark code reads as a rendering fault.

### Virtualization

A `CodeEditor` with a `MaxHeight` builds only the lines the viewport can show, plus a margin either
side so a scroll of one line builds nothing. Above and below the window sits one spacer each, so the
content is still as tall as the file and the scrollbar tells the truth.

Both numbers come from layout, through two new channels on `ScrollView`:

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // where it IS, whenever that changes
    OnViewportChanged = height => …,   // how tall it turned out to be
}
```

They are the out channel to `Offset`'s in channel, and they are what makes any long list possible:
without them the offset lives in the host and no component can ask. The first frame has neither and
builds everything, which is right for a snippet; the second knows both and narrows.

## The web half

`CodeSurface` lowers to a focusable `div` with the caret and the selection bands as absolutely
positioned children, and its `keydown` calls the SAME `CodeKeymap.Handle` the macOS host calls. The
controller, the document, the tokenizers and the undo history underneath it are eqc output from the
same C#. Nothing in the browser path reimplements an editor behaviour, which is the only way the
two targets cannot drift.

`code-editor.spec.ts` drives the surface the way a browser does: a keydown with modifier flags, a
pointerdown with client coordinates. It is the write-once proof for the editor: every behaviour
the native host asserts is exercised on the web path too.

## What the editor includes

| Layer | |
|---|---|
| Document, positions, ranges | ✅ |
| Tokenizers (C#, TS/JS, Python, JSON, XML, text) | ✅ |
| Incremental highlighter | ✅ |
| Undo/redo with coalescing | ✅ |
| Controller: typing, pairs, indent, comment, motion, find, bracket match | ✅ |
| IDE contracts: completion, hover, folds, diagnostics, decorations, gutter | ✅ |
| `CodeBlock` component (read-only pixels, gutter, markers, decorations) | ✅ |
| `MeasureText` / `MonoAdvance` on the context (both targets) | ✅ |
| `CodeEditor` component (caret, selection, keyboard, mouse) | ✅ |
| `CodeKeymap`, one key mapping both targets call | ✅ |
| The web surface, driven by its own spec (`code-editor.spec.ts`) | ✅ |
| Find (⌘F), bracket matching, ranged decorations | ✅ |
| Virtualization: a window over the lines, both numbers from layout | ✅ |

The model, the surface and the finishing behaviours are covered in `eQuantic.UI.Native.Engine.Tests`
(`CodeModelTests`, `CodeEditorControllerTests`, `CodeEditorSurfaceTests`, `CodeEditorFinishTests`).
Every behaviour above is asserted there, which is also the best place to read what the editor
promises.

---

## Related

- [Design System](DesignSystem): the type scale (including the mono face) and the token palette the
  editor colours with.
- [Write-Once Components](WriteOnceComponents): how the component layer above this model reaches
  both targets.
