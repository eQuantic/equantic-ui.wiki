# Code Editor

> 🌐 This page in: **English** · [Português](CodeEditor-pt-BR) · [Español](CodeEditor-es) · [Français](CodeEditor-fr) · [Deutsch](CodeEditor-de)

`CodeBlock` shows code and `CodeEditor` edits it, with the keys, the find bar and the undo a person
expects from a code editor. Both draw the same tree on the web and on Photon.

```csharp
[Page("/editor")]
public sealed class EditorPage : StatefulComponent
{
    private string _code = "var total = items.Sum(item => item.Price);";
    private string _position = "Ln 1, Col 1";

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        new CodeEditor(_code, "csharp")
        {
            Height = 320,
            OnChanged = code => _code = code,
            OnSelectionChanged = range => SetState(() =>
                _position = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}"),
        },
        Text(_position, TypeRole.Caption),
    ]);
}
```

The editor keeps its own document. `_code` is the text it opens with, and `OnChanged` hands back the
whole text after every edit, for a save or a preview.

The page comes in two parts:

- **Using it in a page:** [`CodeBlock`](#codeblock-the-read-only-surface),
  [`CodeEditor`](#codeeditor-the-editable-surface) and its keys,
  [find](#finding-matching-and-files-too-long-to-build) and [the diff view](#the-diff-view).
- **Building an IDE on it:** the model under both components, from [the pieces](#the-pieces) and the
  controller's commands to the contracts a language service fills, [completion](#completion),
  [problems](#problems-and-the-card), [signature help](#signature-help) and [folding](#folding).

How the editor draws and measures, and why it lands on the same cell on both targets, is in
[Code Editor Internals](CodeEditorInternals).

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
    ActiveLines = [4],              // the debugger's current line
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

## `CodeEditor`: the editable surface

The same drawing, plus the three things that make it an editor: a caret, a selection, and a
keyboard.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,        // as tall as its place: an IDE's pane
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

The component owns a `CodeEditorController` and hands it to a `CodeSurface` node. An IDE reaches
for `editor.Editor` to run commands nobody typed (a formatter, a rename, a language server's edit),
and they undo like anything else, because they go through the same primitive.

`OnChanged` is raised for an edit and `OnSelectionChanged` for a move, each only when its own
thing changed: an arrow is not an edit, and a status bar listens to the second.

### One keymap, two surfaces, two traditions

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="enum KeyboardConvention" src="src/eQuantic.UI.Primitives" -->

`CodeKeymap.Handle(editor, key, modifiers, convention, clipboard)` is where a key NAME becomes a
command. It is plain C#, so it transpiles with everything else and both surfaces call the same
function: a Photon host from its key event, the browser from its `keydown`. Nothing about what ⌥← or
⇧Tab means is decided in a realizer.

It speaks both keyboard traditions, because they disagree on exactly the keys an editor lives on:
⌘← is "line start" on a Mac and Ctrl+← is "one word back" everywhere else. The host says which one
its users live in (`KeyboardConvention.Apple` on macOS and iPadOS, `Standard` everywhere else), and
`KeyModifiers.Command` is ⌘ on the one and Ctrl on the other.

| Key | Apple | Standard |
|---|---|---|
| ← → | a character; `⌥` a word; `⌘` the line's edge | a character; Ctrl a word |
| ↑ ↓ | a line; `⌘` the document's edge | a line (Ctrl+↑ and Ctrl+↓ scroll a view, and are left to the host) |
| Home / End | the line's edge; `⌘` the document's | the line's edge; Ctrl the document's |
| PageUp / PageDown | a page | a page |
| `⇧` + any of them | extends from the anchor | extends from the anchor |
| Enter | a new line, inheriting the indentation (one level more after `{`) | the same |
| Tab / `⇧`Tab | indent / outdent: the selection, or to the next tab stop; in a snippet, its next or previous stop | the same |
| Backspace / Delete | a character; `⌥` a word; `⌘`⌫ the line up to the caret; leading whitespace goes a whole step | a character; Ctrl a word |
| undo / redo | `⌘Z` / `⇧⌘Z`, and `⌘Y` | Ctrl+Z / Ctrl+Shift+Z, and Ctrl+Y |
| select all, copy, cut, paste | `⌘A` `⌘C` `⌘X` `⌘V`; a copy with nothing selected takes the line | Ctrl+A, C, X, V, the same |
| comment | `⌘/` toggles line comments (nothing in a language that has none) | Ctrl+/ |
| lines | `⌥↑` `⌥↓` move them, `⇧⌥↑` `⇧⌥↓` copy them, `⇧⌘K` deletes them, `⌃J` joins them (`⌘J` too: a browser reports Ctrl as the command key) | Alt+↑ ↓, Shift+Alt+↑ ↓, Ctrl+Shift+K; no join key, as in VS Code |
| a new line, wherever the caret stands | `⌘↩` below its line, `⇧⌘↩` above | Ctrl+Enter, Ctrl+Shift+Enter |
| carets | `⌥⌘↑` `⌥⌘↓` add one above or below every caret, `⌘D` the next occurrence, `⇧⌘L` every one; `⌥` and a press adds or takes away one, `⇧⌥` and a drag select a column | Ctrl+Alt+↑ ↓, Ctrl+D, Ctrl+Shift+L; Alt and a press, Shift+Alt and a drag |
| go to, and back | `⌃G` a line, `⇧⌘O` a symbol; `⌃-` and `⌃⇧-` walk the jump list | Ctrl+G, Ctrl+Shift+O; Alt+← and Alt+→ |
| definitions and references | `F12` the definition, `⌘F12` the implementations, `⇧F12` the references, `F4` `⇧F4` through them; `⌘` and a press on a name | F12, Ctrl+F12, Shift+F12, F4 and Shift+F4; Ctrl and a press |
| Escape | leaves a snippet, then takes away the other carets, then releases Tab (below) | the same |

**Keys are commands, and the keymap is data** (*Since 0.2.0-preview.66*). Every key runs a
`CodeCommand`, and `CodeKeymap.Defaults(convention)` is the table above, a `CodeKeyBinding` from a
`KeyChord` to a command, one table for each tradition. A chord names its modifiers exactly: ⌥← steps
over a word on a Mac, and ⌃⌥⇧← is nobody's, so a chord the table does not name is the host's. One
chord may name several commands, tried in order until one runs: ↓ is the completion list's next entry
while a list shows, then the signature panel's next overload, then a line down.

**Commands, and keys of your own.** `CodeEditorController.Execute(command)` runs a command with no key,
as a menu or a palette does, and answers whether it did anything, and `CanExecute` says whether it would, so a menu can grey an item out. A command that finds nothing to
do answers false, and the next command its chord names runs. An app puts its own bindings over the defaults with
`CodeEditor.KeyBindings` (or the controller's `KeyBindings`): a chord it binds is its own, and binding one to `CodeCommand.None` gives it back to the host, the default chords that start on it
with it. Its
bindings come before every default, the first halves of its chords of two keys too, so an app's chord
that starts on ⌘A starts there though the defaults select all on ⌘A. A binding of two keys names the
chord that comes first, as ⌘K ⌘I does, waits for its second half only while its command could run, and
the key that completes it is the editor's even when the command finds nothing to do.

```csharp
new CodeEditor(source, "csharp")
{
    KeyBindings =
    [
        new CodeKeyBinding(KeyChord.Command("d"), CodeCommand.SelectAll),
        new CodeKeyBinding(KeyChord.Command("a"), CodeCommand.None),   // ⌘A is the page's again
        new CodeKeyBinding(KeyChord.Command("u"), CodeCommand.ToggleLineComment) { First = KeyChord.Command("k") },
    ],
}
```

**Tab is the editor's, and Escape gives it back.** An editor takes Tab, which is the point, and a
keyboard user must still be able to leave it. Escape releases the trap, so the next Tab moves focus
on instead of indenting, and any other key sets it again. Escape itself is left unclaimed, so it
still means what it means around the editor (it closes the dialog the editor sits in), and on
Photon it also takes the keyboard out of the editor. A read-only editor never takes Tab at all.
Inside a dialog it is the same: the dialog cycles only a Tab the editor did not take, so an editor at
either end of a dialog still indents, and after Escape the next Tab moves on as the dialog cycles.

**Text comes from the platform, never from a key.** What a keystroke produces is the platform's
business (a dead key, an input method, AltGr on a European layout, dictation, "á" from three
events), so text arrives as a string and goes to `HandleText`, where auto-closing pairs and the
step-over-the-closer rule live. An input method's composition is IN the document while it is being
built, underlined in the code's own ink, and commits as one edit; cancelling it leaves the document
as it was. The clipboard is the platform's too: on the web the copy keys are left to the browser's
own copy, cut and paste events, which carry the text, so a paste from another application lands. Copy and Cut write through the browser's own copy event, which
the key fires, on whatever key they are bound to, as VS Code's do, and a cut deletes only what reached
the clipboard. A Paste on a key the browser pastes on waits for its paste event, which brings the text
with no prompt, and a Paste bound to any other key reads through the Clipboard API
(`navigator.clipboard.readText()`), as VS Code's web build does: the browser may first ask the person's
permission, and a refused read pastes nothing.

### The gutter stays where it is

*Since **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

The numbers are a column of their own, BESIDE the sideways scroll and inside the vertical one: they
travel down the file with the code and stay put as it slides across.

The two other arrangements are wrong in the same way. Inside the scroll, the numbers would leave
with the code and a reader would lose the number of the line they are reading. Overlaid on top of
it, the code would slide UNDER an opaque column and real characters would disappear: `using` would
become `eQuantic.UI.Core;`, which looks like a rendering bug and is actually a layering one.

Beside it, both stay true and neither compensates for the other. The price is stated in the metrics:

```
ContentLeft  =  the code's own left padding          ← where column 0 begins
             ≠  gutter + padding                      ← the gutter is not counted
```

Column zero is where the caret, the selection band and every decoration start counting, so its
origin is one property and not three, and moving it moves all three at once. The GAP between the
numbers and the code belongs to the gutter, not to the code: padding inside the scroll slides away
with it, and the digits would end up touching the first character.

## Finding, matching, and files too long to build


### Find

`⌘F` (Ctrl+F) opens a bar over the top-right corner, over and not above: code that jumps when you
open find has lost the line you were looking at. Every match is washed and the CURRENT one is
outlined, because "next match" that moves something invisible has told you nothing.

An IDE with its own find UI skips all of it and sets `Search` directly: its
matches are marked while the editor's own bar is closed or its field empty.

#### The keyboard in the find bar

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="CloseFind" src="src/eQuantic.UI.Components" -->

- **The field takes the keyboard** when the bar opens, and keeps it: Enter and the chevrons step
  through the matches, and the count reads `3/17`. It counts what ITS field looks for, so an empty
  field shows no count.
- **A step selects the match**, which reveals it, and the app hears the move on
  `OnSelectionChanged`, as it does when a key moves the caret.
- **Escape closes the bar** wherever the keyboard is, in the bar or in the code, and gives the
  keyboard back to the code.
- The close button is named in the interface's language (`SdkStrings.CloseFind`).

### Find by pattern, and replace

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

Three choices stand beside the field, as in VS Code: match case, whole word and regular expression. A
whole word is a match that cuts no word at either edge, in plain text and in a pattern alike. `⌥⌘F`
(Ctrl+H) opens the bar with a replace field under the first, and so does the chevron before the field.

| | Apple | Standard |
|---|---|---|
| find, and find with the replace field | `⌘F`, `⌥⌘F` | Ctrl+F, Ctrl+H |
| the next match, and the one before | `⌘G` `⇧⌘G`, F3 `⇧`F3 | F3, Shift+F3 |
| match case, whole word, regular expression | `⌥⌘C`, `⌥⌘W`, `⌥⌘R` | Alt+C, Alt+W, Alt+R |
| replace one, replace all | `⇧⌘1`, `⌥⌘`Enter | Ctrl+Shift+1, Ctrl+Alt+Enter |
| select every match, a caret on each | `⌥`Enter | Alt+Enter |
| in the find field | Enter the next, `⇧`Enter the one before | the same |
| in the replace field | Enter replaces one, `⌘`Enter every one | Enter replaces one |

- **What is looked for starts from the selection**, when it is on one line, escaped when the regular
  expression is on. The search outlives the bar: F3 goes on through the matches with the bar closed.
- **A pattern is .NET's `Regex` on every target.** It runs over each line by itself, so `^` and `$` are a
  line's ends, unless it can match a line break, as `\n` or `\W` can: then a match may span lines. A
  pattern that cannot be searched says why under the field and marks nothing. In a page, a backreference
  (`\1`) is one of those until match case is on, because a browser compares it by another rule.
- **Replacing writes over the match you see.** The first press selects it, the next one writes over it and
  goes on. Replacing all is one undo step. With the regular expression on, the replacement reads .NET's
  substitutions (`$1`, `${name}`, `$&`, `$$`) and `\n`, `\t` and `\\`. In plain text it is written as it is.
- **The bar says where you are**, `3 of 12` or that there are no results, in the interface's language, and a
  screen reader hears it change. A read-only editor finds and offers no replacement.

`CodeEditorController.Find` is the session the bar draws, so an app drives it with no key:

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Find.Search = new CodeSearch(@"(\w+)\.Name", MatchCase: true, IsRegex: true);
editor.Find.Replacement = "Name($1)";
editor.Find.Next();         // selects the first match after the caret
editor.Find.Replace();      // writes over it and selects the next
editor.Find.ReplaceAll();   // every match that is left, as one undo step
```

The editor on screen shows each of them, and `OnChanged` and `OnSelectionChanged` hear it as they hear a key.
The keys that open the bar answer only where it is drawn: in a `CodeDiff`'s sides and in a cell being edited
they go on to the browser's own find. If you draw a bar of your own over a controller, say so with
`editor.Find.HasBar = true`.

Its commands run from a menu as any other does (`Execute(CodeCommand.FindReplace)`), and a key of your own for
one of them answers in the code and in the bar. A `CodeSearch` is also what `FindAll`, `FindNext` and the
editor's `Search` take, for an IDE with a find UI of its own:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", WholeWord: true) }
```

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
| `Squiggle` | a wave under it: a problem |
| `Dots` | three dots under its start: a hint |
| `Strike` | a rule through it: deleted in a diff, unreachable code |

On an `Inverse` slab every one of them takes the DARK half of its colour, for the same reason the
tokens do: a light-mode token over dark code reads as a rendering fault.

### Virtualization

A BOUNDED `CodeEditor` builds only the lines the viewport can show, plus a margin either side so a
scroll of one line builds nothing. Above and below the window sits one spacer each, so the content is
still as tall as the file and the scrollbar tells the truth.

Everything else a build draws is windowed with the lines: the selection's bands, the matches of a
search (found once per search, not per build) and every other mark are made for the lines in view
only, and the widest line, which sets the code's width, is measured once per document. A scroll step
over 50,000 lines with everything selected and a search on takes about 3 ms.

Both numbers come from layout, through two channels on `ScrollView`:

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // where it IS, whenever that changes
    OnViewportChanged = height => …,   // how tall it turned out to be
}
```

They are the out channel to `Offset`'s in channel, and they are what makes any long list possible:
without them the offset lives in the host and no component can ask. The first frame has neither and
builds everything, which is right for a snippet; the second knows both and narrows. On the web the
viewport is measured once the render has been written, and again whenever it changes size with no
render at all (the window resized, a splitter dragged), so a `Fill` editor in a pane that grew builds
the rows the pane now shows.

#### How tall the editor is

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="public SizeValue Height" src="src/eQuantic.UI.Components/CodeEditor.cs" -->

`Height` says how tall the editor is. `Hug`, the default, is as tall as the code, up to `MaxHeight`
when one is set; `Fill` takes the height its place gives it, which is how an IDE's pane uses it; and
a fixed height is that many dp. Anything but an uncapped `Hug` is bounded, and a bounded editor with a
`MaxHeight` takes its place's height up to the cap. Without a bound there is no viewport and no
window, and every keystroke builds every line.

A bounded editor's code fills its viewport however short the file: a press under the last row puts the
caret at the end of the document, as in any code editor, and a drag from there selects back to where
it stops. A diff's fillers after its last line are rows too, and a press on one lands on that line at
its column, as on any filler. *Since 0.2.0-preview.61*.

`Fill` follows the layout rule: in a parent with no bound of its own, a page that scrolls for
instance, it is as tall as the code, on both targets. Give it a place with a height.

#### A short file fills the viewport

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool FillViewport" src="src/eQuantic.UI.Primitives" -->

The code fills its viewport by LAYOUT, from the first frame, and never makes the editor scroll by
itself: a short file scrolls by nothing, with line numbers or without, wherever a scrollbar takes
space. Both scroll
views fill their viewports (see [One coordinate space](CodeEditorInternals#one-coordinate-space)), so the code is as
tall as the room under the sideways scrollbar, which a browser leaves out of a scroller's content box.

### Asking for the keyboard

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="FocusVersion" src="src/eQuantic.UI.Primitives" -->

An IDE puts the keyboard back in the code after a panel over it closes, or when a file opens:

```csharp
editor.Editor.RequestFocus();
```

The request belongs to the MODEL (`ICodeSurfaceModel.FocusVersion`), so whichever host draws the
surface honours it, once: a request made before the first frame is honoured when the surface is
drawn, and one already honoured is not honoured again when the surface is drawn somewhere else. The
editor's own find bar uses it as it closes.

`Autofocus` is honoured once per MOUNT, as a browser does: a field or an editor that appears takes the
keyboard from whatever held it, because it appeared because someone opened it, and one that leaves
and comes back asks again.

## The diff view

*Since **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiff" src="src/eQuantic.UI.Components" -->

`CodeDiff` draws two versions of a text and what differs between them, as a review does. It is a
write-once component: the same tree on the web and on Photon.

```csharp
new CodeDiff(before, after, "csharp")
{
    OriginalCaption = "Invoice.cs (main)",
    ModifiedCaption = "Invoice.cs",
    MaxHeight = 460,
    OnChanged = text => Save(text),   // every edit of the modified side, with its whole text
}

// A change as git writes it: one file of a patch, which reads only.
CodeDiff.OfPatch(CodePatch.Parse(patchText)[0], "csharp")
```

- **Side by side**, the two sides are level at every change: the side with fewer lines is padded, so
  the line after a change is on the same row on both. **Inline** (`Inline = true`, or the toolbar's
  switch), the lines a change removed are drawn between the lines that replaced them, with the
  original's numbers beside the modified's.
- A changed line is washed across its row, and the words that changed inside it are marked, from
  `CodeDiffer`'s inner changes.
  A changed word is drawn in the theme's primary text, on a wash weak enough that it reads at 4.5:1 or more in
  every theme, light and dark: the syntax colours are chosen for the code's own surface, and inside a changed
  word the change is what there is to read. *Since 0.3.0-preview.2*.
- A run of unchanged lines longer than `Context` (3 each side of a change) folds into one row that
  says how many lines it holds, and opens on a press. A step, a search or a caret that lands inside a
  fold opens it.
  A fold takes a press but no Tab stop, and neither does anything else drawn in a side's text: the keyboard
  reaches what a fold hides through the side's caret. *Since 0.3.0-preview.2*.
- **F7** and **Shift+F7** step to the next and the previous change (VS Code's Alt+F5 too), and so do
  the toolbar's arrows, wrapping at either end. A step moves both carets, which is what reveals the
  change on both sides. The keys are the diff's own: of two diffs on a page, the one the keyboard is
  in steps.
- Each side is numbered as its file is. A patch's sides are numbered as the patch says, and the lines
  a patch leaves out are a row with its hunk's header in their place.
- The modified side EDITS when the diff is of two texts and not `ReadOnly`, and it is compared again
  after every edit. As with `CodeEditor.InitialCode`, `Modified` opens the document, and the document
  is the diff's own from the first keystroke. `Editor` is the modified side's controller, which an
  IDE drives like any editor's.
- Both sides are in one vertical scroll, so they cannot drift apart, each with its own sideways
  scroll. `Height` is Hug (up to `MaxHeight`), Fill or fixed, and only the rows in view are built.

Under it, `CodeBlock` draws ROWS rather than lines when it is given a `CodeRows` map (`Rows`): a
padding row (`CodeFiller`), a line of another document drawn between two of its own
(`FillerDocument`), and a fold (`CodeCollapse`). A diff is one use of it, and a view of an app's own
that needs rows its document does not have is another.

What pins it: the component on Photon's layout (`CodeDiffComponentTests`: the sides level, the inline
order, a fold that opens on a press through the host's own dispatch, the steps and their wrap, an
edit compared again, a patch's view, the keys of two diffs), the rows under it (`CodeBlockRowsTests`),
and the sample's `/diff` page, walked in a browser.

## Comparing two texts

*Since **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiffer" src="src/eQuantic.UI.Code" -->

`CodeDiffer` answers what differs between two texts: the lines, and within each changed region the
words. It is what a diff view draws and what an IDE reads to show a file against its last commit.

```csharp
var changes = CodeDiffer.Compare(original, modified);   // two CodeDocuments
foreach (var change in changes)
{
    // OriginalCount lines from OriginalStart became ModifiedCount lines from ModifiedStart.
    // A count of 0 is an insertion, or a deletion, at that line.
    foreach (var inner in change.Inner)
    {
        // inner.Original became inner.Modified: the words, in each side's own positions.
    }
}

CodeDiffer.CompareLines(originalLines, modifiedLines);   // or two lists of lines
```

The line diff is Myers' shortest edit script, the one git computes with `--minimal`: as few lines
removed and added as the two texts allow. The common head and tail are trimmed first, so the cost
follows the size of the change rather than the size of the file. The word diff runs the same
algorithm over the tokens of a changed region (runs of word characters, runs of whitespace, any
other character by itself, and a surrogate pair whole), with a line break between two lines, so a
line split in two reads as the break it is.

Two ranges too far apart to search, past 2,000 rounds, are marked whole: a longer script than the
shortest, and still a right one. A count of rounds and not a clock, so .NET and the web stop at the
same point and answer the same. A changed region with more than 20,000 tokens on a side is marked
whole too, with no words, and it is known as soon as the limit is passed: the tokens past it are
never built, so a line of a million punctuation marks costs what 20,000 do.

What pins it: the shapes a diff view shows, by hand; 500 random pairs against a longest common
subsequence (the script rebuilds the modified text, and is as short as it can be); git's own
`--minimal` counts on real files of the repository's history; and the twin in the served runtime,
compared change by change, words included, with the C#.

## The pieces

The SDK ships the **model of a code editor**, not just a syntax-highlighted box: a document made of
lines, an incremental highlighter, an undo history that thinks in words, and a controller whose
methods are the commands an IDE puts on its menus. The model lives in `eQuantic.UI.Code`, an
assembly of its own between Primitives and Components that the SDK brings with them: pure logic
with **no pixels**, which is what lets an app built on it unit-test its own editing commands without
a screen, and what lets the same editor run as GPU pixels on native and as DOM on the web.
Primitives keeps only the `CodeSurface` node and the protocol a realizer talks to the editor through
(`ICodeSurfaceModel`), so a realizer knows nothing about the engine and the engine nothing about any
realizer.

> **Why a model layer at all?** Because "an editor" is 90% arithmetic: which column a caret lands
> on after ↓ through a short line, what Backspace does inside indentation, which brace matches
> which. Wire that into a control and it can only be tested by clicking. Keep it here and it is
> tested by asserting.

| Type | What it is |
|---|---|
| `CodeDocument` | The text, kept as **lines**. Immutable: every edit returns a new document (that is what undo keeps). |
| `CodePosition` / `CodeRange` | A line+column, and a **directed** pair (anchor → focus) so shift+arrow knows which end it is dragging. |
| `ICodeLanguage` | A line-at-a-time tokenizer with carry-over state, plus the language's `Rules`. |
| `CodeHighlighter` | The colours of a document, kept up to date **incrementally**. |
| `CodeHistory` | Undo/redo: a step is the edits one command made, and a run of typing coalesces into one. |
| `CodeEditorController` | Every editing command, on a document and a selection: the editor minus the pixels. |
| `CodeLineCells` | Where one line lands on the grid: the cell each text element begins at, and the line's width in cells. |
| `ICodeSurfaceModel` | What a realizer may tell the editor (a key, some text, a composition, the pointer, the clipboard, focus) and ask it (the carets to paint, and what a screen reader hears it hold, `Reading`). In Primitives, beside `CodeSurface`, which says whether what it holds is invalid and why (`Invalid`, `Description`), as a text entry does. |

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
spans lines can work at all: a block comment, a C# verbatim or raw string (`@"…"`, `"""…"""`,
interpolated or not), a JS template literal, a Python docstring. Token kinds are a small closed set
(`Keyword`, `Type`, `String`, `Number`, `Comment`, `Operator`, `Punctuation`, `Function`,
`Attribute`, `Property`, `Constant`, `Plain`), because a design system has one palette for code.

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

And its **words**, `IReadOnlyList<string> Keywords`: the reserved words, the built-in types and the
constants, which a completion offers wherever a word starts. A language derived from
`CurlyBraceLanguage` gets them from the tables it colours with (`ReservedWords`, `TypeWords`,
`ConstantWords`), so the colours and the completion read one list. *Since 0.2.0-preview.61*.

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

## The controller

`CodeEditorController` is the editor's behaviour. An IDE drives it from its own key map, its own
menu or its own language server; the component is only what draws it.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // auto-closes, caret lands inside
editor.InsertNewLine();           // inherits indentation, opens a block, drops the closing brace
editor.Indent();                  // caret → next tab stop; selection → every line
editor.ToggleLineComment();       // ⌘/ adds, or removes when all lines already are
editor.JoinLines();               // ⌃J: the next line joins, its indentation gone
editor.MoveLines(CodeDirection.Backward);
editor.AddCursor(CodeDirection.Forward);  // ⌥⌘↓: a caret below every caret
editor.AddNextOccurrence();       // ⌘D: the word, then its next occurrence
editor.InsertSnippet(CodeSnippet.Parse("Log($1);$0"));  // Tab walks its stops
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // a refactor: undoes like anything typed
```

### The behaviours you get for free

- **Pairs**: an opening bracket closes itself; typing the closing half over the auto-inserted twin
  steps over it instead of doubling it; deleting the opening half takes the closer with it; a quote
  inside a word stays an apostrophe (`don't`).
- **Indentation**: a new line inherits the current indent and gains a level after `{`; Enter
  between `{}` opens the block and drops the closer to its own line; a closing bracket typed where
  only indentation stands before it steps back one level, to the block it closes; Backspace in
  leading whitespace removes a whole step; Tab goes to the **next stop**, not a fixed number of
  spaces.
- **A selection survives its edit**: Tab, `⇧`Tab and `⌘/` leave the lines they indented or
  commented selected, so pressing again does the same again.
- **Lines** (*Since 0.2.0-preview.66*): ⌥↑ and ⌥↓ move the lines the selection takes past the line
  beside them, the selection with them and a problem on them too, since the line they pass is the one
  written again; ⇧⌥↑ and ⇧⌥↓ copy them above or below themselves; ⇧⌘K deletes
  them; ⌘↩ and ⇧⌘↩ open a line below or above the caret's from anywhere on it, indented as Enter
  indents. ⌃J joins them, or the caret's line with the next, as VS Code joins: the next line's leading
  spaces and tabs go, and one space joins the two unless the first is empty or already ends in a space
  or a tab, which collapse to that one space (a no-break space is text). The sorts,
  `CodeCommand.SortLinesAscending` and `SortLinesDescending`, have no key, as in VS Code, and run from
  a menu or a palette through `Execute`: they order case aside, then by code unit, the same on both
  targets, where a culture's collation would not be. Each operation is one undo step, and undo and
  redo bring the selection back with the lines. A selection that ends at column 0 does not take that
  line, the rule Tab and ⌘/ follow, and a join takes it, as VS Code's does.
- **Several carets** (*Since 0.2.0-preview.66*): ⌥⌘↑ and ⌥⌘↓ add a caret above or below every caret, ⌘D
  selects the word at the caret and then adds its next whole occurrence, ⇧⌘L selects every occurrence, ⌥
  and a press adds a caret or takes one away, and ⇧⌥ and a drag select a column. Every command then runs at
  every caret as one undo step: typing, deleting, Enter, Tab and ⌘/, the line operations (the carets on
  lines that meet move as one block), a paste (a line for each caret goes a line to each, any other text
  whole to every one) and a completion accepted. Carets that meet are made one, as VS Code merges its
  cursors, and the primary is the one placed last, as Rider's is: the one brought into view and the one
  Escape keeps. `Selections` reads and places them all, the primary first. An input method composes at
  the primary, and what it commits is typed at every caret.
- **Movement**: a run of ↓ through ragged lines remembers the column it started from; word steps
  stop where a reader would; a plain → collapses a selection to its edge.
- **Undo**: a run of typing is **one** step; moving the caret ends the run; typing over a
  selection is one step with what replaced it, and a paste is a step of its own; a new edit kills
  the redo branch.

### Events

```csharp
editor.Changed += change => { /* dirty flag, language server, diff */ };
editor.SelectionChanged += range => { /* status bar: Ln 12, Col 4 */ };
```

`Changed` carries the `CodeChange`: the edits one change made, in the order made, each a `CodeEdit` with
its range, removed text, inserted text and the selection on each side
(*Since 0.2.0-preview.66*). An IDE subscribes to
**edits, not keystrokes**, because a paste and a refactor are edits nobody typed. Undo and redo raise the
edits they made too (*Since 0.2.0-preview.65*), and a change with no edits, `Replaced`, means only a
document replaced whole; `edit.Carry(range)` says where a range stands after an edit, the rule the
editor's own problems travel by.
A command that edits in more than one place, a line moved, is one undo step of several replacements,
heard as one change once all are made, each range where the ones before it left the text, as a language
server's content changes are, and its undo and redo are heard the same way. The document is the change's
result when it is heard, so a listener carries its ranges through every edit before it reads the text,
and a range it reports while it hears the change stands where it was reported. A change a listener makes
as it hears one is made on the text that one left, and every listener hears it after it.
`CodeHistory.Record` takes a `CodeStep`, a step's edits and every selection on each side of them, and `Undo` and `Redo` answer the replacements they made and the selections they put back
(*Since 0.2.0-preview.66*).
The inserted text is the text the document holds, its lines broken where the document breaks them:
a paste that held CR or CRLF arrives with LF, and undo after it restores the document exactly.

## Extension points for an IDE

These are contracts the **app** implements; the editor's job is to place what they return.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => [];
    Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation);
    Task<CodeCompletionItem> ResolveAsync(CodeCompletionItem item, CancellationToken cancellation) =>
        Task.FromResult(item);
}

public interface ICodeDiagnosticProvider { Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(…); }
public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeSignatureProvider { Task<CodeSignatureHelp?> SignatureHelpAsync(…); }
public interface ICodeFoldProvider    { Task<IReadOnlyList<CodeFold>> FoldsAsync(…); }
```

Asynchronous because the answer usually crosses a process boundary, and an editor that blocks on it
is an editor that stutters. `IndentationFoldProvider` is the default fold provider: it works for
every language, including the ones nobody wrote a parser for.

Data an app hands in per frame:

| Type | For |
|---|---|
| `CodeDiagnostic` | The wave under the code, the mark in the gutter, the card's message **and** the row in the problems list. One record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). See [Problems and the card](#problems-and-the-card). |
| `CodeDecoration` | Any extra mark over a range: search matches, the symbol under the caret, a matching bracket, a diff hunk. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Breakpoints, git status, the statement a debugger stopped on. |

## Completion

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="sealed class CodeCompletion" src="src/eQuantic.UI.Code" -->

`CodeEditorController.Completion` is the editor's completion: the
providers it asks, and the list while one is open, as a model a test drives with keystrokes and any
host draws. `CodeEditor` draws the list ([below](#the-list-codeeditor-draws)); an IDE that draws
its own reads `IsOpen`, `IsLoading`, `Items`, `Selected` and `Start`, and listens to `Changed`.

```csharp
var editor = new CodeEditorController(source, CodeLanguages.CSharp);
editor.Completion.Providers.Add(languageService);                   // what an IDE knows
editor.Completion.Providers.Add(new CodeKeywordCompletionProvider()); // the language's own words
editor.Completion.Providers.Add(new CodeWordCompletionProvider());    // the words already in the file
```

A controller starts with **no** provider, and with none no list opens and no key goes to one: a
list nothing draws must never take Enter. `CodeEditor` hands its controller the language's words and
the document's unless it is told otherwise (`Completions`).

`CodeWordCompletionProvider` answers before the keystroke returns, so it reads the lines nearest the
caret first, and no more than 50,000 characters of them, the caret's own line around the caret: a word
started costs the same in a file of any length, and what a long file (or a minified line) leaves out
is what lies farthest from the word being typed.

### When it asks

A list asks its providers **once**, when a word starts, and filters what they answered on every
keystroke after that, here and at once: a language service is asked per word, never per key.

| What | Asks | For the word that starts |
|---|---|---|
| One of a provider's `TriggerCharacters` (the `.` after a name) | that provider alone | after the character |
| A word started by typing, outside a comment or a string, and not a number | every provider | at the word's start |
| ⌃Space (Ctrl+Space on Windows and Linux) | every provider | at the word before the caret, or at the caret |

A provider that answers `IsIncomplete` is asked again whenever the word changes, with the trigger
`Incomplete`; the others keep their answers while the word grows. A complete answer covers the words that
extend the word it was asked for, and no other: once the caret goes back past that word, its provider is
asked again for the word as it stands, with the trigger the list opened with. An answer that arrives after its word was left, or
after a newer request, is dropped, and its request's token is cancelled. An answer that finishes on
another thread is applied on the UI thread, as `SetState` is.

Every provider answers on its own (*Since 0.2.0-preview.66*). Each answer shows as it lands, listed in
the order of `Providers` whatever order the answers land in, and the entry selected stays selected.
The list closes for want of entries only once every provider asked has answered, and `IsLoading` is
true while one is still out. Asking a provider again, after an `IsIncomplete` answer, cancels its own
request and no other, so a slow provider's answer still lands. An incomplete answer is asked for again once the word is not the one its provider was asked
for last, so a request still out for a letter since backspaced is replaced too, and an answer that
withdraws every entry its provider offered takes them away as it lands, while another provider is
still out too. `Changed` tells of a list opening once its requests are out, so `IsLoading` already
says so.

### The keys, while a list shows

| Key | Does |
|---|---|
| ↓ ↑ | Walk the list, round from the last entry to the first. With one entry showing, they move the caret. |
| PageDown PageUp | A page (`PageSize`), stopping at either end. |
| Tab | Accept the selected entry. |
| Enter | Accept it when that changes the text; a word typed out in full ends its line instead. |
| Escape | Close the list, and only the list: the trap on Tab stays armed and a dialog around the editor stays open. |
| A commit character (`CommitCharacters`) | Accept, then type the character: `Console.` takes `Console` and goes on to its members. |

Every other key, ⌃Space and the list's own among them, arms the trap on Tab again: after Escape,
⌃Space and Escape, Tab still indents.

Accepting writes over the word typed, or over the provider's own range (`Replacing`), whose end keeps
its distance from the end of the line: what is typed or deleted at the caret moves it, and a move of
the caret does not. It leaves the caret after the text, and is one undo step. The
list closes when the caret leaves the word (another line, before its start, a selection, a character
that ends a word), when the editor loses the keyboard and when its document is replaced.

### Ranking

`CodeFuzzyMatch` is the filter, and it is public for anything else that narrows as a person types:
the pattern's characters in order, case aside, the first where a part of the word starts (`bc` finds
`BarChart`, `col` finds `Column`, `lum` finds nothing), and the best way to lay one over the other,
a run above the same characters apart. Equal matches go by the provider's `SortText`, then the label.
Among the best matches, an entry a provider marks `Preselect` is selected. Two providers offering one
entry (one label, one inserted text) list it once, as the first provider's copy that matches the
word. An entry that inserts a snippet is another entry than one that inserts text, so a language's `for`
and a snippet named `for` are both listed.

### Writing a provider

```csharp
public sealed class ColumnNames(IReadOnlyList<string> columns) : ICodeCompletionProvider
{
    public Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation) =>
        Task.FromResult(new CodeCompletionList(
            columns.Select(name => new CodeCompletionItem(name, CodeCompletionKind.Field)).ToList()));
}
```

The contracts are the Language Server Protocol's, typed, so an LSP client is an adapter: the context's
`Typing` trigger is LSP's `Invoked`, `IsIncomplete` its `isIncomplete`, `Replacing` its edit range,
`ResolveAsync` its `completionItem/resolve`, and the token its `$/cancelRequest`. `CodeCompletionKind`
has every kind LSP has.

A provider's failure is its own: one that throws, whose answer faults, or whose callback on the token
throws when the list cancels it (a connection that dropped) is reported through `Failed`, and the list
goes on with what the others offered. No keystroke fails for it. An `OperationCanceledException` is
the request's own cancellation only when the list cancelled it, and the provider's failure otherwise.

### Snippets

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSnippet" src="src/eQuantic.UI.Code" -->

An entry can insert a snippet: text with tab stops, written in the Language Server Protocol's snippet
syntax, which VS Code's snippets and every language server's items are written in. `CodeSnippet.Parse`
reads it, and never fails: what is not syntax is text, as VS Code reads it.

| Syntax | What it is |
|---|---|
| `$1`, `${1}` | a tab stop |
| `${1:name}` | a placeholder, selected when its stop is reached; placeholders nest |
| `${1\|one,two\|}` | a choice: its options show as a list at the stop |
| `$0` | the final stop; with none, the snippet's end |
| a stop written twice | a mirror, typed with its stop |
| `$TM_SELECTED_TEXT`, `$TM_CURRENT_LINE`, `$TM_CURRENT_WORD`, `$TM_LINE_INDEX`, `$TM_LINE_NUMBER` | the variables; `${NAME:default}` gives one a default, and an unknown one is a placeholder holding its name |

```csharp
// An entry that inserts one, from an app's own provider or a language server's adapter:
new CodeCompletionItem("for", CodeCompletionKind.Snippet)
{
    Snippet = CodeSnippet.Parse("for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}"),
};

// Named snippets, as a VS Code snippet file lists them:
editor.Completion.Providers.Add(new CodeSnippetCompletionProvider(
[
    new CodeSnippetDefinition("for", "for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}", "A loop"),
]));

// An app's own command, a toolbar's button:
editor.InsertSnippet(CodeSnippet.Parse("Console.WriteLine($1);$0"));
```

Once inserted, a snippet is a session, `editor.Snippet`, as VS Code's is:

- Tab goes to the next stop and ⇧Tab to the one before, every place a stop is written selected with it: a
  mirror is a caret, so what is typed at the stop is typed at each. Reaching the final stop ends the
  session, and so do Escape, an undo and a caret that leaves the snippet. ⇧Tab at the first stop outdents.
- The stop the carets stand at takes in what is typed at its edges, and the others do not: typing at the
  end of `${1:a}` beside `$2` lengthens the first and leaves the second after the typing.
- A stop nested in a placeholder that was typed over is gone.
- A choice shows its options as a list at the stop, every one while the placeholder is selected, and the
  one taken is written over every place the stop is written.
- With several carets, a copy goes in at each, and a stop is typed in every copy at once.
- Every line after the first takes the indentation of the line the snippet is inserted on, and a tab at
  the start of a line is the language's indent step.
- The placeholders are washed in the theme's informational tint, on the web and on Photon.

An LSP adapter maps an item whose `insertTextFormat` is `Snippet` to `Snippet = CodeSnippet.Parse(insertText)`.
A transformation (`${1/(.*)/${1:/upcase}/}`) is read and dropped: its stop goes in as it would without one.

### The list `CodeEditor` draws

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ICodeCompletionProvider>? Completions" src="src/eQuantic.UI.Components" -->

While its completion shows a list, `CodeEditor` draws it at the word it
completes, through the code surface and in the code's own coordinates, so the list moves with the code
as the code scrolls.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    // What it completes from, in this order. Null, the default, is the language's words and the
    // document's; an empty list is no completion at all.
    Completions = [languageService, new CodeKeywordCompletionProvider(), new CodeWordCompletionProvider()],
}
```

A read-only editor completes nothing, whatever it is given, and turning an editor read-only closes
the list it shows and drops an answer still on its way. The editor hands the providers to its
controller once, and again only when the list holds other providers (a list the parent changed in
place included), so a parent that rebuilds with the same ones changes nothing, and a list already
showing goes on with the providers it was asked of. It takes out only what it put in: a provider an
app added to `Editor.Completion.Providers` itself stays beside them.

- **Where it stands.** One line under the word, with its labels lined up with what was typed. When a
  page of rows does not fit below inside the editor's viewport and fits above, it stands over the
  line; when neither side holds a page, it takes the roomier one and shows as many rows as fit, never
  fewer than one. Its right edge stays inside the viewport. An editor that hugs its code has the
  code's height as its viewport, so a two-line editor shows a short list; a bounded editor's code fills
  its viewport, so a short file in a tall pane has the pane's room.
- **What a row says.** The rows are the code's own lines, the editor's line height in its code face:
  the entry's kind as a letter, in the colour the code gives what it names, its label with what the
  word matched in the accent colour, and its detail, muted. The selected entry is washed, and its
  documentation shows under the list (over it, when the list stands above the line) once its
  provider resolved it, as up to four lines of plain text. It takes the room the rows leave on that
  side and no more, as many of its lines as fit or none: the rows never yield to it, so the list
  does not jump as the selection moves between entries with and without documentation. A row longer
  than the list cuts its detail first and its label after it, each ending in an ellipsis, counting
  the cells the code's grid gives each character (a wide character or an emoji takes two) and never
  cutting inside one, and its name for assistive technology keeps both whole.
- **A page.** The list shows up to twelve rows and builds only those, the first following the
  selection past either end. PageUp and PageDown step by the rows shown, and a mark on the right says
  where the page is in the whole.
- **A press** on a row accepts it, and the keyboard stays in the code (`Pressable.CanRequestFocus`).
  A press on the list that no row takes moves no caret.
- **Assistive technology.** On the web the list is the code input's listbox: while it shows, the input
  says `aria-autocomplete="list"`, names the list in `aria-controls` and the
  selected option in `aria-activedescendant`. On Photon the rows announce as options after the code
  field, the selected one selected.

| Letter | Kinds |
|---|---|
| `m` | method, function, constructor |
| `v` | field, variable |
| `p` | property |
| `e` | event |
| `C` `S` `I` `E` `T` `N` | class, struct, interface, enum, type parameter, module |
| `c` | constant, enum member |
| `#` | value, unit, colour |
| `k` | keyword |
| `s` | snippet |
| `o` | operator |
| `r` `f` `d` | reference, file, folder |
| `a` | text (a word of the document) |

Fenced, on purpose: a wheel over the list scrolls the code and not the list, which the arrows and the
page keys walk; and the documentation is plain text until the hover card renders Markdown.

## Problems and the card

*Since **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="class CodeDiagnostics" src="src/eQuantic.UI.Code" -->

An editor shows the problems in its code, and explains what the pointer
rests on. Two sessions on the controller hold them, as the completion is one:
`CodeEditorController.Diagnostics` (`CodeDiagnostics`) and `CodeEditorController.Hover`
(`CodeHoverSession`), driven by keys, text and pointers in a test with no screen. `CodeEditor` draws
both.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    Diagnostics = lastBuild.Problems,      // what the app knows: a build's output, an analyzer run
    DiagnosticProviders = [_analyzer],     // asked as the text changes
    HoverProviders = [_languageService],   // what explains the code
}
```

### The problems

- **Two sources, one list.** The problems the app reports (`Diagnostics`, or `Report` on the session)
  and the latest answer of each provider are shown together, in document order, the worst first among
  those that start together. A report replaces only what the app reported before, and an answer only
  what that provider answered before. A parent that builds again with other problems hands them to the
  editor its position keeps; the same problems again change nothing.
- **Asked as typing pauses.** An edit restarts a wait of `Delay` (500 ms); when it ends, every provider
  is asked about the document as it stands. One request is out at a time: the next edit cancels its
  token, and an answer that arrives after a newer edit is dropped, whether its provider honoured the
  token or not. `Check()` asks at once, which the editor does when its providers are handed. A
  provider that throws raises `Failed`, and the others' problems still show.
- **A problem travels with the text it is about.** Every edit carries each problem through it the moment the document takes it, undo and redo included, until whoever reported it reports again: text typed before it moves it, text
  typed right before or right after it is not in it, and a rewrite of its text stays covered by it. A document replaced whole drops them all. A problem reported at any moment describes the text as it stands then, one a listener reports while it hears a change included (*Since 0.2.0-preview.66*). `CodeEdit.Carry(range)` is the same rule, public, for
  anything else an IDE keeps over the text.
- **Drawn in its severity.** An error, a warning and an information are a wave under their range, in
  the destructive, the warning and the info colour; a hint is three dots under its first characters,
  muted (`CodeDecorationKind.Dots`). A problem with no width is drawn under the character where it
  stands. The gutter marks each line holding an error or a warning, the worst deciding, unless the
  app's own marker is on that line.
- **F8 and Shift+F8** put the caret at the start of the next or the previous problem, wrapping at
  either end, and show its card. They are the editor's only while it holds a problem.
- **Only a change is announced.** `Changed` is raised when the problems differ from the ones held. A
  provider is known by reference, as a controller is, so keep it in a field: one made in `Build` is a
  new provider every build, and is asked again at once.

```csharp
public sealed class TodoFinder : ICodeDiagnosticProvider
{
    public Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var found = new List<CodeDiagnostic>();
        for (var line = 0; line < document.LineCount; line++)
        {
            var at = document.Line(line).IndexOf("TODO", StringComparison.Ordinal);
            if (at < 0) continue;
            found.Add(new CodeDiagnostic(new CodeRange(new CodePosition(line, at), new CodePosition(line, at + 4)),
                "Something is left to do.", CodeDiagnosticSeverity.Information) { Source = "todo" });
        }
        return Task.FromResult<IReadOnlyList<CodeDiagnostic>>(found);
    }
}
```

### The card

- **A pointer at rest.** Resting over a character for `Delay` (300 ms, VS Code's `editor.hover.delay`)
  shows the card for the word under it, or for the problem under it outside any word. A pointer
  passing over asks nothing, and neither does one that drags. Past the end of a line, in the gutter
  and under the last line the pointer is over no character, and a card it showed closes.
- **What it holds.** The problems reported where it was asked, the worst first, each with its
  severity's mark, its message and, muted, its source and its rule; then what the providers answered,
  a signature in the code face and its text, in the order of `Providers`. It shows as soon as anything
  is there to show and grows as later answers arrive; an answer for a word the pointer left is
  dropped. The problems are the ones there now: one reported after the card showed joins it, and one
  taken away leaves it, the card closing when nothing is left.
- **Where it stands.** Above the line it explains, its left edge at the word's, and below the line when
  the view has no room above; inside the view sideways, however far the code slides. It is as wide as
  its longest line, up to 80 columns and the view, and each text wraps to at most eight lines.
- **How it closes.** It stays while the pointer is on the word or on the card itself: a pointer on the
  card is the card's, and a press there moves no caret. It closes when the pointer rests elsewhere or
  leaves the editor, on Escape (which the card takes before anything around the editor does, a list
  asked for and not yet showing going with it), on a
  press in the code, and when the completion list opens: one thing at a time stands over the caret.
- **The keyboard.** ⌘K ⌘I (Ctrl+K Ctrl+I) shows the card for the caret at once, and F8 the card of the
  problem it went to. A card the keyboard asked for stays while the pointer passes, closes when the
  caret moves or the text changes, and is a polite live region on both targets, so a screen reader
  says what the key brought up; a card the pointer asked for is not, since a pointer resting asks
  nobody to speak.

```csharp
public sealed class Summaries(IReadOnlyDictionary<string, string> summaries) : ICodeHoverProvider
{
    public Task<CodeHover?> HoverAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation)
    {
        var word = document.WordAt(position);
        var name = document.TextIn(word);
        return Task.FromResult(summaries.TryGetValue(name, out var text)
            ? new CodeHover(word, text) { Signature = $"class {name}" }
            : null);
    }
}
```

The card is a note of the code surface (`CodeSurface.Notes`), drawn over the code and the caret in the
code's own coordinates, as the completion list is its options, so it moves with the code. The
dashboard sample's `/code` screen has both: a misspelt field is an error, and fixing it takes its wave
away.

Fenced, on purpose: the card takes no keyboard, so a long answer is cut rather than scrolled; its text
is plain until it renders Markdown; and an IDE's problems panel is the app's own, over
`Diagnostics.Items` and `Diagnostics.Changed`.

## Signature help

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSignatureHelpSession" src="src/eQuantic.UI.Code" -->

While a call is being written, a panel over the caret's line shows the
signature being called and marks the argument the caret is on, as VS Code's parameter hints do.
`CodeEditorController.SignatureHelp` (`CodeSignatureHelpSession`) holds it, driven by keys and text in
a test with no screen, and `CodeEditor` draws it.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    SignatureProviders = [_languageService],   // what explains the calls
}
```

- **When it opens.** Typing one of a provider's `TriggerCharacters` (`(` by default) asks every provider, as VS Code does (the character says when to ask, and each provider reads
  the call itself), and ⇧⌘Space (Ctrl+Shift+Space) asks every provider at the caret. An editor
  with no provider claims neither key and asks nothing.
- **While it shows.** Every edit and every move of the caret asks again after `Delay` (120 ms, VS
  Code's), and one of a provider's `RetriggerCharacters` (`,` by default) asks at once. One request is
  out at a time, and an answer that arrives after a newer one is dropped. Every provider is asked at
  once, and the panel shows the first answer, in the order of `Providers`, that holds a signature, so a
  slow provider holds back no other. A provider that throws raises `Failed`.
- **The provider decides.** Its answer (`CodeSignatureHelp`) says which signature applies
  (`ActiveSignature`) and which argument the caret is on (`ActiveParameter`, or a signature's own), a
  named argument included; the editor counts no commas. An answer with no signature closes the panel,
  which is how it closes once the caret leaves the call. `CodeSignatureContext` says why the provider
  was asked (`Trigger`, `Character`), whether a panel shows (`IsRetrigger`) and what it shows
  (`Active`).
- **The keys.** With more than one signature, ↓ and ↑ walk them, round the ends, and ⌥↓ and ⌥↑
  (Alt+↓, Alt+↑) do so beside a completion list, which keeps the plain arrows while it lists more than one entry, as VS
  Code's does. The choice holds while
  the call keeps as many signatures. With one signature, or while a card hides the panel, the arrows
  move the caret and ⌥↑ and ⌥↓ the lines (*Since 0.2.0-preview.66*). Escape closes the panel, after a
  list and a card, which it closes first, a list asked for
  and not yet showing going with it, and Tab still indents. The keyboard leaving, another document and the providers being taken out close it too.
- **Where it stands.** Above the caret's line, its left edge at the caret, and below the line when the
  view has no room above. With a completion list showing it takes the other side of the line, so both
  show, and is not drawn when that side has no room. A hover card hides it without closing it.
- **What it shows.** The signature's label in the code face, the argument the caret is on in the
  accent colour (each parameter's label found in the signature's, in order and as a whole word), and,
  with overloads, which one shows of how many (`2/3`); then the parameter's label and documentation;
  then the signature's documentation. It is a polite live region on both targets.

```csharp
/// <summary>The calls to Add, in miniature: a real app hands its language service.</summary>
public sealed class AddCalls : ICodeSignatureProvider
{
    private static readonly CodeSignature Add = new("void Add(decimal amount, string note)")
    {
        Documentation = "Adds an amount to the total.",
        Parameters =
        [
            new CodeSignatureParameter("decimal amount") { Documentation = "More than zero." },
            new CodeSignatureParameter("string note"),
        ],
    };

    public Task<CodeSignatureHelp?> SignatureHelpAsync(CodeDocument document, CodePosition position,
        CodeSignatureContext context, CancellationToken cancellation)
    {
        var text = document.Line(position.Line);
        var before = text[..Math.Min(position.Column, text.Length)];
        var open = before.LastIndexOf("Add(", StringComparison.Ordinal);
        // Outside a call to Add, or past its closing parenthesis: no signature, and the panel closes.
        if (open < 0 || before.IndexOf(')', open) >= 0) return Task.FromResult<CodeSignatureHelp?>(null);
        var argument = before[open..].Count(c => c == ',');
        return Task.FromResult<CodeSignatureHelp?>(new CodeSignatureHelp([Add]) { ActiveParameter = argument });
    }
}
```

The panel is a note of the code surface, as the card is, so it moves with the code. The dashboard
sample's `/code` screen explains the ledger's calls (`LedgerSignatures`), and reads a string, a character or a comment by the
SDK's own C# tokens (`CodeHighlighter.TokensFor`), where a comma or a parenthesis separates nothing:
type `Add(` in it, or `new Invoice(`.

Fenced, on purpose: the documentation is plain text until the panel renders Markdown; a parameter is
its label, found in the signature's, where LSP also allows the label's offsets, which an adapter turns
into the text they cover; and the overloads are walked with the keys, the panel drawing no arrows to
press.

## Going to a line, a symbol, and back

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeGoTo" src="src/eQuantic.UI.Code" -->

`⌃G` (Ctrl+G) and `⇧⌘O` (Ctrl+Shift+O) open a field over the top of the code, as VS Code's quick input
stands over its editor. `CodeEditorController.GoTo` (`CodeGoTo`) holds it, driven by keys and text in a test
with no screen, and its text keeps VS Code's prefixes: `:` goes to a line and `@` to a symbol, so deleting
one and typing the other goes from one to the other.

- **A line** is read as VS Code reads it: `40`, `40:5`, `40,5` or `40#5`, a negative number counting from
  the end, a number past either end the nearest line, and the column a visible column, where a tab takes the
  cells to its stop.
- **A symbol** is what the editor's symbol providers declare, flattened as VS Code's outline flattens it,
  each with the name of the symbol that holds it. What is typed filters them: the first word against the
  name and the others against the container (`@add ledger`), ranked with the completion's matcher. With
  nothing typed, the symbol the caret stands in is selected, and ↑ ↓ and the page keys walk the list.
- **The code follows what is read**: it is centred on the line or the symbol, whose lines are washed, and
  the caret stays where it was. Enter goes there and gives the code the keyboard back, and Escape gives back
  the view exactly as it stood. A press in the code closes the field where the view stands and lands where
  you pointed, as a click in VS Code's editor hides its quick input.

The symbols come from `ICodeSymbolProvider`, shaped after LSP's `textDocument/documentSymbol`, so an adapter
maps `range`, `selectionRange`, `kind` and the deprecated tag one to one:

```csharp
public sealed class Outline : ICodeSymbolProvider
{
    public Task<IReadOnlyList<CodeSymbol>> SymbolsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeSymbol>>(
        [
            new CodeSymbol("Ledger", CodeSymbolKind.Class, wholeClass, whereItsNameIs)
            {
                Children = [new CodeSymbol("Balance", CodeSymbolKind.Method, wholeMethod, whereItsNameIs)],
            },
        ]);
}

new CodeEditor(source, "csharp") { SymbolProviders = [_outline] };   // kept in a field, as every provider is
```

**The jump list.** Every move of the caret is heard by `CodeEditorController.JumpList`, by the rules of VS
Code's navigation history: a move of ten lines or more is a new place, a nearer one replaces the place it
left, and a jump, a line or a symbol gone to, is always a place of its own. `⌃-` and `⌃⇧-` (Alt+← and Alt+→
on Windows and Linux) walk it, a place out of view is centred, and fifty places are kept. The places are
carried through every edit, as Rider's are, so a line inserted above one does not send the walk to the line
that was there.

**Revealing a position.** `RevealInCenter(position)` and `RevealInCenterIfOutsideView(position)` bring a
position to the middle of the view without moving the caret, as Monaco's methods of the same names do. The
editor knows the view it is drawn in (`View`) and asks it to scroll (`VerticalScroll`, `HorizontalScroll`),
and `CodeEditor` hands the requests to its scroll views, which go where a `ScrollView.Request` asks, once per
request: Flutter's `ScrollController.jumpTo`, as data.

Fenced, on purpose: the `::` offsets and the `@:` grouping by kind, VS Code's later additions; a history
across documents, which belongs to an IDE that holds several, as VS Code's lives in its workbench and not in
Monaco; and the strike through a deprecated symbol, which is drawn in the muted ink until the vocabulary has
a strike for text.

## Definitions and references

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeDefinitions" src="src/eQuantic.UI.Code" -->

`F12` goes to where the name at the caret is defined, `⌘F12` (Ctrl+F12) to where it is implemented, and
`⇧F12` finds where it is used, as VS Code binds them. `GoToDeclaration` and `GoToTypeDefinition` are commands
too, which VS Code gives no key, for an app's menu to run through `Execute`.

- **One answer is gone to**: the caret at its start, the line brought near the top of the view when it is out
  of it (a fifth of the view above it, five lines at the least, as VS Code reveals what it goes to), and the
  jump recorded in the jump list, so `⌃-` comes back.
- **Several are listed** in the go-to field, over the code: a row for each place, the text of its line with
  the name marked, and its line and column. The place nearest the caret is selected, the code is centred on
  the selected one and its lines washed, what is typed filters the rows by their text, Enter goes there and
  Escape gives back the view exactly.
- **None is said** in a card at the caret, in VS Code's words ("No definition found for 'amount'"), until the
  caret moves, the text changes or a key is pressed.
- **On the definition itself**, `F12` finds its references instead, VS Code's alternative command.
- **`F4` and `⇧F4` walk the places of the last list**, the next and the one before, whether the list still
  shows or not, each a jump. The places are carried through every edit, as the jump list's are, so fixing
  every use of a name in turn keeps walking the right places.

**`⌘` over a name** (Ctrl on Windows and Linux) asks where it is defined, and when a provider answers, the
name is underlined and the pointer becomes a hand; a click there goes to the definition. Pressing `⌘` with the
pointer at rest shows the link too, and releasing it, another key, a drag, an edit or a scroll takes it away.
`⌥` and a press still add a caret, on every target.

**A place in another document is the app's.** The editor holds one document, so a definition in another file
raises `OnOpenRequested` with its `CodeLocation`, and the app opens the file and puts the caret there:

```csharp
new CodeEditor(source, "csharp")
{
    DefinitionProviders = [_names],   // kept in fields, as every provider is
    ReferenceProviders = [_names],
    OnOpenRequested = place => Open(place.Document!, place.Range.Start),
};
```

The answers come from `ICodeDefinitionProvider` and `ICodeReferenceProvider`, shaped after LSP's
`textDocument/definition` (with `declaration`, `typeDefinition` and `implementation`, the four asked through
one method and told which by `CodeDefinitionKind`) and `textDocument/references`. A `CodeLocation` is a range,
and the document it is in, null for the editor's own:

```csharp
public sealed class Names : ICodeDefinitionProvider, ICodeReferenceProvider
{
    public Task<IReadOnlyList<CodeLocation>> DefinitionsAsync(CodeDocument document, CodePosition position,
        CodeDefinitionKind kind, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeLocation>>(
            [new CodeLocation(whereItIsDeclared), new CodeLocation(range) { Document = "src/Ledger.cs" }]);

    public Task<IReadOnlyList<CodeLocation>> ReferencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) => Task.FromResult(everyUse);
}
```

Every provider is asked at once, their answers are joined in the document's order, each place once, and an
answer that comes after the caret moved or the text changed is dropped. `RevealNearTopIfOutsideView(position)`
is the reveal a definition uses, for an app's own command.

Fenced, on purpose: VS Code's peek, an editor embedded between the lines, where the list previews in the
editor itself; the definition's source in a hover while `⌘` is held; opening to the side (`⌘⌥` and a click);
and a history across documents, which an IDE that holds several owns.

## Where a name stands, and renaming it

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeRename" src="src/eQuantic.UI.Code" -->

Rest the caret on a name and every other place it stands in the document is washed, the places that write it in
another colour than the ones that read it. `F2` renames it: a field opens under the name with the name selected
in it, Enter writes the new one everywhere, and Escape leaves the text as it was.

- **With no language service the text answers**: the same word, whole and in the same case, all in one colour.
  `HighlightOccurrences = false` turns the washes off.
- **Typing takes the washes away**, and they come back when the caret next moves. The find's matches and the
  brackets are drawn over them.
- **A rename is one undo step**, and `OnChanged` hears it as it hears a key. A name left as it was, or blank,
  closes the field and asks nothing.
- **What cannot be renamed says why** in a card at the caret, in the provider's own words, and nothing is written.
- **`F2` is the editor's only when it can rename**: with no provider, or in a read-only editor, the key goes on to
  your app.

```csharp
new CodeEditor(source, "csharp")
{
    OccurrenceProviders = [_names],   // kept in fields, as every provider is
    RenameProviders = [_names],
    OnEditRequested = documents => Write(documents),
};
```

**The edits in other documents are the app's.** The editor holds one document, so it writes the edits of that one
and hands the others to `OnEditRequested`, all in one call. Without it those edits are lost, and the name is
renamed in this file alone.

Both answers are shaped after LSP (`textDocument/documentHighlight`, `prepareRename` and `rename`):

```csharp
public sealed class Names : ICodeOccurrenceProvider, ICodeRenameProvider
{
    public Task<IReadOnlyList<CodeOccurrence>?> OccurrencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeOccurrence>?>(
            [new CodeOccurrence(declaration, CodeOccurrenceKind.Write), new CodeOccurrence(use, CodeOccurrenceKind.Read)]);

    public Task<CodeRenameTarget?> PrepareAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameTarget?>(isDeclaredHere
            ? new CodeRenameTarget(document.WordAt(position))
            : CodeRenameTarget.Refused("A name of the framework cannot be renamed."));

    public Task<CodeRenameEdits?> RenameAsync(CodeDocument document, CodePosition position, string newName,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameEdits?>(new CodeRenameEdits(
        [
            new CodeDocumentEdit([new CodeTextEdit(declaration, newName), new CodeTextEdit(use, newName)]),
            new CodeDocumentEdit([new CodeTextEdit(elsewhere, newName)]) { Document = "src/Ledger.cs" },
        ]));
}
```

Providers are asked one at a time, in the order you gave them, and the first that answers is taken. Null says "not
mine" and leaves the name to the next one. An answer that comes after the caret left the name, or after the text
changed, is dropped, and edits that overlap or stand outside the document write nothing at all.

An editor of your own over a `CodeEditorController` drives the same two sessions. It says that it draws them
(`editor.Occurrences.Enabled`, `editor.Rename.HasField`), reads `editor.Occurrences.Items`, and calls
`editor.Rename.Start()`, `Accept()` and `Close()`.

## What can be done at the caret

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeActions" src="src/eQuantic.UI.Code" -->

A light bulb stands by the caret's line when your language service has something to offer there. A press on it, or
`⌘.` (Ctrl+. elsewhere), lists the actions with the fixes first, and the one you choose is written as one undo step.

- **The keyboard stays in the code**: ↑ and ↓ move along the list, Enter runs the action and Escape closes the list.
  Any other key closes it too, and does what it always does.
- **An action that cannot run is dimmed and says why**, and the arrows pass over it.
- **`⌘.` with nothing to offer says so**, in a card at the caret.
- **The bulb never covers the code.** It takes the line's indentation, or the same place on a line beside it where
  nothing is written, or the end of the line. When none of these is in view it is not drawn, and `⌘.` still answers.
- **`⌘.` is the editor's only when somebody can answer it**: with no provider, or in a read-only editor, the key goes
  on to your app.

```csharp
new CodeEditor(source, "csharp")
{
    ActionProviders = [_fixes],       // kept in fields, as every provider is
    FormattingProviders = [_format],
    OnEditRequested = documents => Write(documents),
};
```

A provider answers with `CodeAction`s, shaped after LSP's (`textDocument/codeAction` and `codeAction/resolve`):

```csharp
public sealed class Fixes : ICodeActionProvider
{
    public Task<IReadOnlyList<CodeAction>> ActionsAsync(CodeActionRequest request, CancellationToken cancellation)
    {
        var actions = new List<CodeAction>();
        foreach (var problem in request.Problems)   // what is reported under the caret or the selection
            if (problem.Code == "CS0103")
                actions.Add(new CodeAction("Change to '_amounts'")
                {
                    Kind = CodeActionKind.QuickFix,
                    IsPreferred = true,
                    Edits = [new CodeDocumentEdit([new CodeTextEdit(problem.Range, "_amounts")])],
                });
        actions.Add(new CodeAction("Extract method")
        {
            Kind = CodeActionKind.Extract,
            DisabledReason = request.Range.IsEmpty ? "Select the statements first" : null,
            Data = request.Range,                   // yours, handed back to ResolveAsync
        });
        return Task.FromResult<IReadOnlyList<CodeAction>>(actions);
    }

    public async Task<CodeAction> ResolveAsync(CodeAction action, CancellationToken cancellation) =>
        action with { Edits = await ExtractAsync((CodeRange)action.Data!, cancellation) };
}
```

Every provider is asked at once, each time the caret rests, and the list joins what they answer: the fixes, then the
actions of the other kinds, and within a kind the preferred ones first. So leave what is costly for `ResolveAsync`, which
is asked only for an action chosen with no `Edits` and no `Run`. `Trigger` says whether the person asked (`Invoked`) or
the caret only rested (`Automatic`), so an action worth no bulb can wait to be asked for.

`Run` is what your app does once the edits are written: create a file, or send a command back to your server. The edits
in other documents go to `OnEditRequested`, as a rename's do, and edits that overlap or stand outside the document write
nothing and run nothing.

An editor of your own over a `CodeEditorController` drives the same session. It says that it draws it
(`editor.Actions.Enabled`), reads `IsOffering`, `Items`, `IsOpen` and `Selected`, and calls `Show()`, `Open()`,
`Accept()` and `Close()`.

## Formatting

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeFormatting" src="src/eQuantic.UI.Code" -->

`⇧⌥F` (Shift+Alt+F) formats the document, and `⌘K ⌘F` (Ctrl+K Ctrl+F) the selection, or the caret's line when nothing
is selected. Each is one undo step, and the keys are the editor's only when it has a formatter and can be written in.

The formatter is yours: a language server, Roslyn, or a command line tool.

```csharp
public sealed class Format : ICodeFormattingProvider
{
    public async Task<IReadOnlyList<CodeTextEdit>?> FormatAsync(CodeFormattingRequest request,
        CancellationToken cancellation)
    {
        if (request.Range is not null) return null;   // this one formats whole documents only
        var document = request.Document;
        var text = await FormatterAsync(document.Text, request.IndentWidth, cancellation);
        var last = document.LineCount - 1;
        var whole = new CodeRange(new CodePosition(0, 0), new CodePosition(last, document.Line(last).Length));
        return [new CodeTextEdit(whole, text)];
    }
}
```

- **Answer the whole text formatted again, if that is what your formatter gives.** The editor writes only what differs, so
  every caret stays on its code, the folds stay folded and the view does not move.
- **An empty list says the text is formatted already**, and leaves nothing to undo. Null says it is not yours to format,
  and the next provider is asked: they are asked one at a time, and the first that answers is taken.
- **An answer about a text that has changed since is dropped.**

To format as you save, call `editor.Formatting.Format()` on a controller of yours, and save when its `Changed` says
`IsFormatting` is over.

## A name in the colour of what it is

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeSemanticTokens" src="src/eQuantic.UI.Code" -->

The editor's grammar colours a name by how it is written: a capital is a type, and a name before a parenthesis is a
function. A language service knows what each name is. Hand it in, and a type, a method, a property and a parameter
are told apart at a glance, on the web and on Photon.

```csharp
new CodeEditor(source, "csharp")
{
    SemanticTokenProviders = [_meanings],   // kept in a field, as every provider is
};
```

A provider answers where each name stands and what it is, as LSP's `textDocument/semanticTokens` does:

```csharp
public sealed class Meanings : ICodeSemanticTokenProvider
{
    public async Task<IReadOnlyList<CodeSemanticToken>?> TokensAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var tokens = new List<CodeSemanticToken>();
        foreach (var name in await NamesAsync(document.Text, cancellation))   // what your language server answers
            tokens.Add(new CodeSemanticToken(
                new CodeRange(new CodePosition(name.Line, name.Start), new CodePosition(name.Line, name.End)),
                KindOf(name.Type)));
        return tokens;
    }

    private static CodeTokenKind KindOf(string type) => type switch
    {
        "class" or "struct" or "interface" or "enum" or "type" or "typeParameter" => CodeTokenKind.Type,
        "method" or "function" or "macro" => CodeTokenKind.Function,
        "property" or "event" => CodeTokenKind.Property,
        "enumMember" => CodeTokenKind.Constant,
        "parameter" => CodeTokenKind.Parameter,
        "decorator" => CodeTokenKind.Attribute,
        "keyword" or "modifier" => CodeTokenKind.Keyword,
        "string" or "regexp" => CodeTokenKind.String,
        "number" => CodeTokenKind.Number,
        "comment" => CodeTokenKind.Comment,
        "operator" => CodeTokenKind.Operator,
        _ => CodeTokenKind.Plain,   // a local variable, a namespace
    };
}
```

- **What you say nothing about keeps the grammar's colour**, so answer the names and leave the rest.
- **`Plain` is an answer too.** It draws a name in the text's own colour where the grammar took it for something else.
- **The colours stay while the person types.** They move with the text until your next answer, and a name being typed
  keeps its own.
- **You are asked when a document opens and 300 ms after an edit**, one question at a time. An answer about a text
  edited since is not lost: it is moved through those edits and drawn, and you are asked again.
- **The first provider that answers is taken.** Null says the document is not yours, and the next one is asked. An
  empty list says there is nothing to colour. One that throws leaves the colours as they are, and
  `editor.SemanticTokens.Failed` says so.

An editor of your own over a `CodeEditorController` has the colours in `Highlighter.TokensFor`, which it draws already.
Add your providers to `editor.SemanticTokens.Providers`, call `Check()`, and draw again when `Changed` is raised.

### A parameter's colour in your theme

`CodeTokenKind.Parameter` is the kind a grammar never finds. A theme with no colours for code of its own takes it from
its palette, with nothing to write. One that answers `Code` says it as it says the others:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.Parameter => _parameter,
    CodeTokenKind.Function => _function,
    // the kinds you already answer
    _ => TextPrimary,
};
```

## What the code leaves unsaid

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeInlayHints" src="src/eQuantic.UI.Code" -->

`Add(1, true)` does not say what the 1 and the true are, and `var total = Sum(lines)` does not say what a total is. A
language service knows both. Hand it in, and the editor says them inside the line, on the web and on Photon.

```csharp
new CodeEditor(source, "csharp")
{
    InlayHintProviders = [_hints],   // kept in a field, as every provider is
};
```

A provider answers what to say and where, for the lines it is asked about, as LSP's `textDocument/inlayHint` does:

```csharp
public sealed class Hints : ICodeInlayHintProvider
{
    public async Task<IReadOnlyList<CodeInlayHint>?> HintsAsync(CodeDocument document, CodeRange range,
        CancellationToken cancellation)
    {
        var hints = new List<CodeInlayHint>();
        foreach (var hint in await InlayHintsAsync(document.Text, range, cancellation))   // what your language server answers
            hints.Add(new CodeInlayHint(new CodePosition(hint.Line, hint.Character), hint.Label,
                hint.Kind == 1 ? CodeInlayHintKind.Type : CodeInlayHintKind.Parameter)
            {
                SpaceBefore = hint.PaddingLeft,
                SpaceAfter = hint.PaddingRight,
            });
        return hints;
    }
}
```

- **A hint is no text.** The arrows step over it, a press on it puts the caret beside it, and what is copied, found and
  read aloud is your document alone.
- **The caret stands by the text the hint is about.** After a parameter's name, so what you type there is the argument,
  and before a type said after a name. A type said before a name, as in a C# lambda, has the caret after it.
- **You are asked about the lines in view and a page on each side**: when a document opens, when a scroll leaves those
  lines, and 300 ms after the last edit. A hint outside the lines you were asked about is not drawn.
- **The hints move with the text while the person types**, until your next answer.
- **Every provider is asked, and their hints are joined**, in the providers' order where two stand at one place. One that
  throws counts as having nothing to say, and `editor.InlayHints.Failed` tells you.
- **A label is one line of at most 43 characters.** A longer one ends in an ellipsis.

`ShowInlayHints = false` hides them and asks nothing, for a setting or a key of your app to turn them on and off.

An editor of your own over a `CodeEditorController` adds its providers to `editor.InlayHints.Providers` and sets
`editor.InlayHints.Enabled = true`. A `CodeBlock` draws the hints when the controller says where its lines land:

```csharp
new CodeBlock("") { Document = editor.Document, LineCells = editor.CellsOf };
```

## What is inside what

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeIndentGuides" src="src/eQuantic.UI.Code" -->

A thin guide goes down each level of the indentation, and the one of the block the caret is in is stronger. Each pair of
brackets has a colour by how deep it is, one of three that repeat, and a bracket that closes nothing has a fourth. The
editor reads both from the text, in every language it knows and in one you register, on the web and on Photon, so you
write nothing for them. Turn off the ones you do not want:

```csharp
new CodeEditor(source, "csharp")
{
    ShowIndentGuides = false,
    ColorBrackets = false,
};
```

- **An empty line has the guides of the block it is in**, whatever white space it holds.
- **On a line that opens or closes a block**, the stronger guide is that block's.
- **A guide stands at each step of the language's `IndentWidth`**, which is where Tab goes. A tab in the text counts to
  its next stop.
- **A bracket in text has neither a colour nor a depth**: in a string, a comment, a quoted key of JSON or a regular
  expression of TypeScript. A closing one pairs with the last of its own kind that is open, so a line half typed
  miscolours itself and not the rest of the file.

A language says which brackets nest, and whether a block ends with its indentation, as Python's do. It colours the pairs
in `Brackets` when it says none of its own, and markup and plain text colour none:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    ColoredBrackets = [('(', ')'), ('<', '>')],   // the pairs that nest
    BlocksEndByIndentation = true,                // no line closes a block
};
```

### The brackets' colours in your theme

A theme with no colours for code of its own takes the four from its palette. One that answers `Code` says them as it says
the others:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.BracketFirst => _outer,
    CodeTokenKind.BracketSecond => _inner,
    CodeTokenKind.BracketThird => _innermost,
    CodeTokenKind.BracketUnpaired => _mistake,
    // the kinds you already answer
    _ => TextPrimary,
};
```

### In a block, and in an editor of your own

A `CodeBlock` draws both when told to:

```csharp
new CodeBlock(source, "csharp") { ShowIndentGuides = true, ColorBrackets = true };
```

In an editor of your own, `editor.IndentGuides` has the guides of the text there is, and reads each line once until the
text changes: `LevelOf(line)` is how many stand on a line, and `Around(line, first, last)` the one of the block it is in,
over the lines you draw. `new CodeIndentGuides(document, rules)` reads those of any document.
`Highlighter.TokensFor(document, line, colorBrackets: true)` answers a line's colours with its brackets in theirs.

## Where you are in a long file

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodePinnedScopes" src="src/eQuantic.UI.Code" -->

As the code scrolls, the line of the class and the line of the method the view starts in stay over it, as in VS Code's
sticky scroll. Each keeps its number, its mark and its colours, and the end of its scope pushes it away. Press one to go
to it, and `⌃-` (Alt+←) brings you back.

The editor reads the scopes from its `SymbolProviders`, the ones [Go to symbol](#going-to-a-line-a-symbol-and-back) asks, so an editor that has them
needs nothing more. With none, nothing is pinned. Turn it off with:

```csharp
new CodeEditor(source, "csharp")
{
    SymbolProviders = [_outline],
    PinScopes = false,
};
```

- **Five lines at most, and never more than a quarter of the view.** When there are more scopes, the outer ones stay.
  `editor.Editor.PinnedScopes.Most` changes the five.
- **A scope is pinned by the line its name is on**, its `SelectionRange`, and not by an attribute or a comment above it.
- **A folded scope is not pinned**, nor is one with nothing between its first line and its last.
- **Nothing the editor brings into view is behind them**, be it the caret as it goes up, a match or a card.
- **The scopes move with the text as you type**, and the providers are asked again once you stop.
- **An editor that grows with its code pins nothing**, since the page is what scrolls there.

### Pinned lines in an editor of your own

The controller says which lines to pin and how far down the view each one stands, and you draw them. `Changed` says when
an answer changes them, and `GoTo(line)` is what a press does. `ScrollPadding` is the room the surface keeps around the
caret when it brings it into view:

```csharp
controller.PinnedScopes.Enabled = true;

// the outermost first
foreach (var line in controller.PinnedScopes.Lines)
    Pin(line.Line, line.Top);

// so the caret is never brought in behind them
var surface = CodeSurface(block, controller,
    scrollPadding: new EdgeInsets(0, controller.PinnedScopes.HeightOver(controller.Caret.Line), 0, 0));
```

## Folding

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeFolding" src="src/eQuantic.UI.Code" -->

A chevron beside the line numbers marks every line a region starts on, pointing down while it is open and
right while it is folded, and a press on it folds or unfolds the region. A folded header keeps its line and
shows `⋯` after its text, a press on which unfolds it, and the lines under it take no row: the caret steps
over them, as VS Code's does. `CodeEditorController.Folding` (`CodeFolding`) holds it, driven by keys and
methods in a test with no screen.

| | Apple | Windows and Linux |
|---|---|---|
| Fold the region the caret is in | `⌥⌘[` | `Ctrl+Shift+[` |
| Unfold it | `⌥⌘]` | `Ctrl+Shift+]` |
| Fold it and every region inside it | `⌘K ⌘[` | `Ctrl+K Ctrl+[` |
| Unfold it and every region inside it | `⌘K ⌘]` | `Ctrl+K Ctrl+]` |
| Fold or unfold it | `⌘K ⌘L` | `Ctrl+K Ctrl+L` |
| Fold every region | `⌘K ⌘0` | `Ctrl+K Ctrl+0` |
| Unfold every region | `⌘K ⌘J` | `Ctrl+K Ctrl+J` |

With no region to act on, a key claims nothing, and reaches whatever else binds it.

- **A fold never hides what is worked on.** An edit that changes a hidden line unfolds the region, and so does
  a caret put on one: a jump, a find, a line or a symbol gone to. A fold that hides a caret puts it at the end
  of the header, and an answer never folds a region over one. A copy or a cut across a fold takes the lines it
  hides, which are the document's.
- **The regions follow the text.** Between answers they are carried through every edit, a folded one staying
  folded, and a region whose header line is removed goes with it. When the next answer comes, a region starting on
  a line that was folded is folded still, as VS Code keeps its folds by their start line.

The regions come from `ICodeFoldProvider`, shaped after LSP's `textDocument/foldingRange`, asked once
the text has rested (`Folding.Delay`, 200 ms). With none, `IndentationFoldProvider` answers, so every
language folds, the ones nobody wrote a parser for included:

```csharp
public sealed class Regions : ICodeFoldProvider
{
    public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeFold>>([new CodeFold(4, 12) { Placeholder = "{ … }" }]);
}

new CodeEditor(source, "csharp") { FoldProviders = [_regions] };   // kept in a field, as every provider is
```

Every provider is asked at once, and their answers are joined as VS Code joins them: one region for each start
line, the one reaching furthest, a region that crosses another dropped, and an answer that comes after the
text changed again dropped, as is one in which a provider failed, so a language server that timed out once
opens nothing that was folded. `Placeholder` is LSP's `collapsedText`, drawn instead of `⋯`.

`Folding.Enabled = false` turns folding off for an editor that draws every line itself, as a spreadsheet's
cell entry does: it then has no region, asks nothing, and its fold keys claim nothing.

Fenced, on purpose: folding by kind (every comment, every `#region`) and by level (`⌘K ⌘1` to `⌘7`), and
folding all but the region the caret is in, VS Code's later additions; folds remembered across documents,
which the app that holds the documents owns; and chevrons shown only while the pointer is over the gutter,
VS Code's default, since the vocabulary has no hover that reaches a column's children.

## What the editor includes

| Layer | |
|---|---|
| Document, positions, ranges | ✅ |
| Tokenizers (C#, TS/JS, Python, JSON, XML, text) | ✅ |
| Incremental highlighter | ✅ |
| Undo/redo with coalescing | ✅ |
| Controller: typing, pairs, indent, comment, motion, find, bracket match | ✅ |
| IDE contracts: completion, hover, signature help, folds, diagnostics, decorations, gutter | ✅ |
| `CodeBlock` component (read-only pixels, gutter, markers, decorations) | ✅ |
| `MeasureText` / `MonoAdvance` on the context (both targets) | ✅ |
| `CodeEditor` component (caret, selection, keyboard, mouse) | ✅ |
| `CodeKeymap`, one key mapping both targets call | ✅ |
| Keys are commands: `CodeCommand`, the tables of both conventions, an app's own bindings (`CodeEditor.KeyBindings`) | ✅ since 0.2.0-preview.66 |
| The web surface, driven by its own spec (`code-editor.spec.ts`) | ✅ |
| Find (⌘F), bracket matching, ranged decorations | ✅ |
| Virtualization: a window over the lines, both numbers from layout | ✅ |
| Both keyboard traditions (`KeyboardConvention`), and Escape releasing Tab | ✅ |
| Text from the platform: input methods, dead keys, the clipboard's own events | ✅ |
| Columns mapped to cells: tabs, wide characters, text elements whole (`CodeLineCells`) | ✅ |
| `Height`: Hug, Fill or fixed, with everything drawn windowed to the lines in view | ✅ |
| Focus requests (`RequestFocus`) and `Autofocus` once per mount | ✅ |
| Server rendering: the surface written by the server, redrawn where it could not measure | ✅ |
| Comparing two texts: lines and words (`CodeDiffer`) | ✅ since 0.2.0-preview.59 |
| The diff view: side by side and inline, folds, steps, editing, patches (`CodeDiff`) | ✅ since 0.2.0-preview.59 |
| Completion: the session, its filter, its keys, the language's and the document's words (`CodeCompletion`) | ✅ since 0.2.0-preview.61 |
| The completion list, at the word it completes (`CodeEditor.Completions`) | ✅ since 0.2.0-preview.61 |
| Problems: reported and asked for, carried through edits, waves, dots and gutter marks, F8 (`CodeDiagnostics`) | ✅ since 0.2.0-preview.65 |
| The card that explains the code: a pointer at rest, ⌘K ⌘I, F8 (`CodeHoverSession`) | ✅ since 0.2.0-preview.65 |
| Signature help: the panel over a call, its overloads, the argument the caret is on (`CodeSignatureHelpSession`) | ✅ since 0.2.0-preview.66 |
| Line operations: move, copy, delete, join, sort, a new line above and below | ✅ since 0.2.0-preview.66 |
| Going to a line and a symbol, and the jump list (`CodeGoTo`, `CodeJumpList`) | ✅ since 0.2.0-preview.66 |
| Definitions and references: F12, ⌘F12, ⇧F12, ⌘ and a click, F4 (`CodeDefinitions`) | ✅ since 0.2.0-preview.66 |
| Folding: the chevrons, the `⋯`, seven keys, a fold that never hides what is worked on (`CodeFolding`) | ✅ since 0.2.0-preview.66 |
| Find by pattern, whole word and case, and replace one or all (`CodeFind`, `CodeSearch`) | ✅ since 0.3.0-preview.3 |
| Where a name stands, and renaming it: the washes, F2 (`CodeOccurrences`, `CodeRename`) | ✅ since 0.3.0-preview.3 |
| What can be done at the caret: the bulb, ⌘. and its list (`CodeActions`) | ✅ since 0.3.0-preview.3 |
| Formatting the document and the selection: ⇧⌥F, ⌘K ⌘F (`CodeFormatting`) | ✅ since 0.3.0-preview.3 |
| What a name means, in its colour: a type, a method, a property, a parameter (`CodeSemanticTokens`) | ✅ since 0.3.0-preview.3 |
| What the code leaves unsaid, said inside the line: a parameter's name, a type (`CodeInlayHints`) | ✅ since 0.3.0-preview.3 |
| What is inside what: the indentation guides and the colour of each pair of brackets (`CodeIndentGuides`) | ✅ since 0.3.0-preview.3 |
| Where you are in a long file: the class and the method pinned over the code (`CodePinnedScopes`) | ✅ since 0.3.0-preview.3 |

The model, the surface and the finishing behaviours are covered in `eQuantic.UI.Native.Engine.Tests`
(`CodeModelTests`, `CodeEditorControllerTests`, `CodeEditorSurfaceTests`, `CodeEditorFinishTests`,
`CodeViewModelTests`, `CodeEditorComponentTests`, `CodeEditorPerfTests`, `CodeDiagnosticsTests`,
`CodeHoverTests`, `CodeEditorProblemsTests`, `CodeSignatureHelpTests`, `CodeEditorSignatureTests`, `CodeKeymapBehaviourTests`, `CodeKeymapTableTests`, `CodeEditorKeyBindingsTests`, `CodeLinesTests`, `CodeNavigationTests`, `CodeGoToViewTests`, `CodeFoldingTests`, `CodeFindTests`, `CodeFindBarTests`, `CodeOccurrencesTests`, `CodeRenameTests`, `CodeRenameFieldTests`, `CodeActionsTests`, `CodeActionViewTests`, `CodeFormattingTests`, `CodeSemanticTokensTests`, `CodeSemanticTokensViewTests`, `CodeInlayHintsTests`, `CodeInlayHintsViewTests`, `CodeIndentGuidesTests`, `CodeBracketColoursTests`, `CodeStructureViewTests`, `CodePinnedScopesTests`, `CodePinnedScopesViewTests`), and the width table on
both sides in `CellWidthOracleTests`.
Every behaviour above is asserted there, which is also the best place to read what the editor
promises.

## Related

- [Code Editor Internals](CodeEditorInternals): how the editor draws, measures and maps a column to
  a cell, on both targets.
- [Design System](DesignSystem): the type scale (including the mono face) and the token palette the
  editor colours with.
- [Write-Once Components](WriteOnceComponents): how the component layer above this model reaches
  both targets.
