# Code Editor Internals

> 🌐 This page in: **English** · [Português](CodeEditorInternals-pt-BR) · [Español](CodeEditorInternals-es) · [Français](CodeEditorInternals-fr) · [Deutsch](CodeEditorInternals-de)

How `CodeBlock` and `CodeEditor` draw: the grid every mark sits on, how a column becomes a cell, the
one coordinate space the code and its marks share, and what the browser's half of the editor does.
Using the editor needs none of it, and [Code Editor](CodeEditor) is where to start. This page is for
the contributor, and for an app whose editor draws something it should not.

## One grid, and a caret you can see

The caret and the selection band are placed by arithmetic (`contentTop + line × lineHeight`,
`contentLeft + cell × columnWidth`), which only works while EVERY part of the editor agrees on
those numbers. Four rules keep them agreeing:

- **One measurement.** `CodeEditor` measures the grid and hands it to `CodeBlock` (`Metrics`), which
  never measures its own. Two measurements drift the moment the two halves are built with contexts
  that differ, and a caret then sits between lines.
- **The marks' ink rides the node** (`CaretColor` / `SelectionColor`), not the realizer. An editor on
  an inverse slab writes with an ink of its own; painted from the page theme, a caret is invisible on
  exactly the surface people type into. Only the blink and the focus gate are stylesheet mechanics:
  500ms per phase, the same the native host blinks from its own clock.
- **Measure with a font CSS can parse.** `FontWeight` lowers to a member name; a canvas given
  `regular 11.5px …` keeps `10px sans-serif` and answers with a proportional advance, silently.
- **One map from a column to its cell** (`CodeLineCells`). A document column counts UTF-16 units and
  the grid counts cells, and the two part at a tab, a wide character or an emoji. The caret, the
  selection, the click, the arrows, Backspace and the drawing all read the same map: see
  [Columns are not cells](#columns-are-not-cells).

## Measuring is part of the context

`ComponentContext.MeasureText(text, style)` and `MonoAdvance(style)` answer how wide a string WOULD
be, in dp, before it is laid out. Native asks the platform text service; the web asks the browser
through a canvas 2D context using the same font stacks the CSS uses, so both answer with the same
numbers each target will lay the text out with, which is what mapping a click to a column depends on.

## Geometry is arithmetic

The face is monospaced, so a (line, cell) IS
`(contentTop + line × lineHeight, contentLeft + cell × columnWidth)`, and a caret repaints on
every keystroke without measuring anything or re-laying-out. Both realizers use the same numbers,
and `CodeBlock.MetricsFor` is the single place they come from; two independent calculations would
drift by a pixel and then by a character. The engine does the arithmetic (`editor.Grid` holds the
metrics), so a realizer paints rectangles it is handed and never turns a column into pixels.

A selection is one BAND PER LINE, never one rectangle over the range: a single rectangle would
cover the indentation of lines the range never touched. The component draws the bands under the
text, in the code's own layers, so they look the same on every target; a realizer paints only the
carets, which have to blink.

## Columns are not cells

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="class CodeLineCells" src="src/eQuantic.UI.Code" -->

A document COLUMN is an offset in the line's UTF-16 text, and a CELL is one advance of the mono face
on screen. They are the same number only while every character is one unit long and one cell wide,
and three things are not:

- **A tab** runs to the next stop, a multiple of the language's indent width: with stops of 4,
  `\tx` puts `x` in cell 4.
- **A wide character** (East Asian wide or fullwidth, and an emoji) takes two cells.
- **A text element** (an extended grapheme cluster: 👍🏽, a flag, `e` with a combining accent) is
  never split: its marks, joiners, modifiers and the second half of a surrogate pair take no cell of
  their own, and no caret stops inside it.

`CodeLineCells` is the one map from each to the other, and everything reads it: the caret and the
selection are placed through it, the block draws the cells it names, a click is its inverse (a point
in the left half of a tab lands before it, in the right half after it), the arrows and Backspace
step by element, and word steps and double clicks select whole elements. On the web the elements
come from `Intl.Segmenter`, which splits text as .NET's `StringInfo` does. Which characters are
wide is a table the engine keeps, and it is compared, on both sides and for every code point, with
the terminal convention the SDK's embedded Bun follows (`CellWidthOracleTests`).

The table follows the Unicode that Bun follows, which is 17 since the SDK embeds Bun 1.4.3 (*Since
0.2.0-preview.62*). The Yijing and Tai Xuan Jing symbols, the counting rods and the emoji Unicode 16
and 17 added take two cells, and a directional embedding, override or isolate takes none. A Hangul
syllable written in conjoining jamo takes the two cells of its consonant: the vowel and the final
are part of its element. A vowel or a final with no consonant before it keeps one cell, since a font
draws it standing alone.

## One coordinate space

*Since **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

The marks are drawn against the SURFACE that holds them, so nothing may scroll inside it. The
viewport lives OUTSIDE `CodeSurface` (the editor builds it), and the surface travels with the code:

```
Stack (the layers, always there)
 ├ Box (the slab, clipped)
 │  └ ScrollView (vertical, when the editor is bounded; fills its viewport)
 │     └ Row                ← there with or without the gutter, and stretches what it holds
 │        ├ the gutter      ← beside the sideways scroll, inside the vertical one
 │        └ ScrollView (horizontal; fills its viewport)
 │           └ CodeSurface  ← moves with the code, so the marks do
 │              └ CodeBlock ← Standalone = false: bare content, no slab, no viewport
 ├ the corner (the caption)
 └ the find bar, while it is open
```

The code is the FIRST layer whether or not anything is over it, the find bar included. A surface that
moves in the tree is a new surface to every host: its scroll starts again at the top, and on Photon
the keyboard points at a path nothing has any more.

Getting this wrong is not subtle once you look for it, and is invisible until you do: a block that
scrolls INSIDE the surface puts the code in one space and the caret in another. Scroll a long line
sideways and the text travels while the caret stays behind; click, and the column is read as though
nothing had scrolled. Putting the viewport outside makes every one of those sums true by
construction: there is nothing left to keep in sync.

Three consequences follow:

- **The content is the VIEWPORT's width, never less than the longest line.** Filling alone is why
  the sideways scroll never scrolled: a scroll view whose content is exactly its own size has
  nothing to move. Sizing to the code alone is the opposite mistake: a click in the empty space to
  the right of a short line would land on nothing.
- **The width comes back FROM layout** (`ViewportWidth`), the way the height already did. The two
  targets disagree about what filling means inside a sideways scroll view (a page resolves 100%
  against the scroller, Photon measures the content unbounded on the scroll axis), and a reported
  number is the one arithmetic both realizers agree on.
- **The height is LAYOUT's, never a number.** The width keeps its number because the marks paint
  across it. A number for the height was wrong twice: the vertical viewport's reported height counted
  the room under the sideways scrollbar, which the code does not have, and it lagged a frame. Both
  scroll views fill their viewports (`ScrollView.FillViewport`), and the row stretches the sideways one
  to the vertical viewport, so the code is as tall as the room under the sideways scrollbar, decided in
  the layout that sizes the viewport on both targets.

## The list and the notes stand in the window

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct SurfaceRoom" src="src/eQuantic.UI.Primitives" -->

What an editor offers and explains belongs to the surface, in the surface's coordinates, and is drawn over the page. Three
parts share the work:

- **The realizer says the room.** `CodeSurface.OnRoomChanged` hears a `SurfaceRoom`: the window less the distance an
  `Anchored` panel keeps from its edges, and the part of the surface in sight inside every scroller and every box that clips
  around it. Photon says it in every frame that draws the surface. The web measures once a pass is written, before the
  browser paints, in every frame while something shows, and after a scroll or a resize while nothing does, since a list
  whose line left the view comes back with it.
- **`CodeOffers` places, once for both targets**: the side of the line, the rows that fit, the width and the documentation.
  The editor keeps the room and builds again for it only while something shows. A surface that was told no room yet, on a page
  the server wrote or in the first build, is placed in the editor's own view.
- **The realizer draws them on top.** On Photon they are laid out with the surface and emitted in the overlay pass, with no
  clip, under a layer opened later. In a browser each stays where it is in the document, so the input still names its list
  and a reader still finds the rows after the field, and is raised into the browser's top layer, where it follows the
  surface. The web keeps the scale the surface is drawn at. Photon keeps its whole transform.

Their focus stops, their shortcuts and their live regions keep the surface's place in the document, whatever is drawn over
what. What is not drawn, because its line is out of sight or because no side has room for it, says so to its session, which
then takes no key.

## The caret comes back into view

*Since **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Arrowing off the edge of a long line, or down past the last visible one, scrolls the caret back into
view. Two things have to be right, and each is easy to get wrong in a way that looks implemented:

- **Which element.** Every keystroke rebuilds the tree, so the surface the handler ran on is
  detached by the time anything runs afterwards, and `scrollIntoView` on a detached caret succeeds
  in silence. The surface carries its path (`data-eq-code`), and the reveal resolves through it.
- **When.** A keystroke's render runs at the end of its task, but a render that one asks for in
  turn waits for the next frame ([Runtime](Runtime)), so the reveal waits for the frame after next,
  the first where the caret is surely where the keystroke put it, and ALSO for a timeout, the same
  pair the render scheduler keeps for such a render, because a hidden or throttled tab stops
  delivering frames and the render happens anyway.

## On a server-rendered page

*Since **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="UNMEASURED_MARK" src="src/eQuantic.UI.Runtime" -->

The server writes the surface (the code, its carets and its input), but it has no fonts: it measures
every string as 0 wide. A component whose own `Build` measured text on the server is marked
(`data-eq-unmeasured`), and hydration draws that subtree again on the client instead of adopting
markup built on widths nobody measured. The gutter of a code block on a server-rendered page is as
wide as its numbers because of it.

## The web half

`CodeSurface` lowers to a `div` with the carets as absolutely positioned children and a TEXTAREA at
the primary caret. Every behaviour is the engine's, called through `ICodeSurfaceModel`: the
controller, the document, the tokenizers and the undo history are eqc output from the same C#, and
nothing in the browser path reimplements an editor behaviour, which is the only way the two targets
cannot drift.

- **`keydown`** carries only what the keymap CLAIMS as a command. A key an app's `Shortcut` claimed
  reaches no element's own handler, as on Photon.
- **Text arrives as input**, never from `keydown`: `beforeinput` for typing, dead keys, AltGr and
  dictation; the composition events for an input method, whose text is drawn in the document while
  it is built and commits once; and the clipboard's own `copy`, `cut` and `paste` events. A surface
  that read characters off `keydown` lost every one of those.
- **The pointer** is mapped by the engine: a press, a drag that extends the selection, Shift+click,
  double and triple click (the count comes from the press, which Chrome reports as 0 on
  `pointerdown` and only counts on `mousedown`).
- **A pointer at rest**, a move with no button down, reaches the model as a hover, and leaving the
  surface as an exit; a note drawn over the code, the card, takes the pointer, so the code under it
  hears nothing and a press there is the note's.
- **The surface is found by its path** (`data-eq-code`) whenever something has to happen after the
  render (a reveal, a focus request), because the element a handler ran on is replaced by it.

`code-editor.spec.ts` drives the surface the way a browser does: a keydown with modifier flags, an
input event, a pointerdown with client coordinates. It is the write-once proof for the editor: every
behaviour the native host asserts is exercised on the web path too.
