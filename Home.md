# eQuantic.UI Documentation Wiki

> 🌐 This page in: **English** · [Português](Home-pt-BR) · [Español](Home-es) · [Français](Home-fr) · [Deutsch](Home-de)

**eQuantic.UI** builds web apps in C# alone. You write a component once, as a C# class: the server
renders it to HTML, the build compiles the same class to JavaScript for the browser, and an
experimental engine, [Photon](Photon), can draw it as a native app on desktop and mobile. There is no
JavaScript, CSS or markup language to write, and nothing to install beyond the .NET SDK.

A page is a C# class:

```csharp
[Page("/")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            Text($"Pressed {_count} times", TypeRole.Title),
            Button("Press me", onPressed: () => SetState(() => _count++)),
        ]);
}
```

`_count` is the page's state, `Build` describes what the page shows, and `SetState` changes the state
and shows the page again. The rest of this documentation builds on that.

## Try it first

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)**: write a component in C#,
press Run, and watch it render. The same compiler your build uses compiles it, so what you see is what
the framework does. Nothing to install.

The site itself, **[ui.equantic.tech](https://ui.equantic.tech)**, is an eQuantic.UI app built from
the packages on nuget.org.

## Where to start

Read these in order the first time. Each page builds on the one before:

1. [Getting Started](GettingStarted): create an app, run it, and read the code the template gives you.
2. [Tutorial](Tutorial): build a todo list with a sign-in, step by step.
3. [Declarative Surface](DeclarativeSurface): how a screen is written, with `Column`, `Row`, `Text`,
   `Button` and your own components.
4. [Components](Components): the component library.
5. [Design System](DesignSystem) and [Styling](Styling): theme the app and style a box.
6. [Forms](Forms): fields, validation and submitting.
7. [Where Your Code Runs](WhereCodeRuns): what runs in the browser, and what on the server.
8. [Routes and Navigation](Routing): pages, links, and moving between them.
9. [Server Integration](ServerIntegration): data from the server with Server Actions, and
   configuration.
10. [Security](Security) and [Signing In](SignIn): who may open a page and call an action, and the
   page where they sign in.
11. [Testing](Testing): test a component without a browser.
12. [Deploying](Deploy): publish the app and run it on a server.

The sidebar keeps that order, then the sections to open when you need them: **How it works** (the
architecture, and what writing once means), **Reference** (the C# the browser runs, every build
diagnostic, and the specialised components), **Other targets** (native apps with Photon, and email),
**Internals** (how the compiler and the runtime are built) and **Releases** (what each release
brought, what it asks of your code, and what comes next).

## Where your code runs

Worth knowing from the first page: a page's fields, its `Build` and its handlers run in the
**browser**, compiled from your C#. Code that must stay on the server (a database, a file, a secret)
goes in a method marked `[ServerAction]`, which the page calls with `await` as if it were local.
[Getting Started](GettingStarted#where-your-code-runs) shows one, and
[Supported C# Features](SupportedFeatures) and [Diagnostics](Diagnostics) say what the browser can run
and what fails the build.

[Where Your Code Runs](WhereCodeRuns) tells the whole of it, with a glossary of the words the
documentation uses for it.

## Version marks

A feature that arrived in a recent release says so under its heading, as *Since
**0.2.0-preview.7***. A section with no mark predates the marks rather than the feature.

On the documentation site, the version menu at the top pins every page to the release you choose.
Nothing disappears: each section that came after that release says which release brings it, so one
read shows what your version has and what upgrading would add. The [Changelog](Changelog) lists every
release, and [Upgrading](Upgrading) what each one asks you to change.

## For contributors

Version marks are derived from git, never written from memory:

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # the commit that added it
git tag --contains $c --sort=v:refname | head -1                        # the first release with it
```

Each mark is written **twice**, and that is deliberate. The italic line is for whoever reads this on
GitHub; the HTML comment beside it is the same fact in a shape a machine can filter on, and it is
invisible here:

```markdown
*Since **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` is what the version was derived FROM, so the next person can re-run the two commands above
against the same thing rather than trusting the number. `src` narrows the search when the name is
not unique, and `note` replaces `symbol` when no single symbol pins the answer.

Where the mark sits is what it covers:

- **Under a heading**, it covers that section, down to the next heading of the same or higher level.
  It is the first thing under the heading, and the only mark there.
- **Before any heading**, it covers the whole page, which is how a page that did not exist in an
  older release says so. `Storage`, `Analytics`, `Markdown` and `Mermaid` do that today.
- **`<!-- eq:releases -->` before any heading** makes each `## <version>` heading the mark of its own
  section, with no italic line, since the heading already names the release. Only the
  [Changelog](Changelog) uses it, and a test fails the build when the Changelog has no entry for the
  release the site is built from.

What a later release adds to a section is a subsection of its own, with its own heading and its own
mark, and the older text stays over it as it was. The site gives a whole section to the last mark in
it, wherever that mark sits, so a mark halfway down tells a reader on an older release that the text
over it is not in theirs. A test reads every page in every language, and fails the build naming each
mark that sits anywhere else.

The site reads these; a test fails the build when the comment and the italic line disagree. Marks
written inside a sentence or in a table cell are prose only, and nothing filters on them yet.

The repository's [`docs/`](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md) index keeps the architecture audits and the plans in flight.
