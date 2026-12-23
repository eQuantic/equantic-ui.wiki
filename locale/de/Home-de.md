# eQuantic.UI Dokumentations-Wiki

> 🌐 Diese Seite auf: [English](Home) · [Português](Home-pt-BR) · [Español](Home-es) · [Français](Home-fr) · **Deutsch**

**eQuantic.UI** baut Webanwendungen allein in C#. Sie schreiben eine Komponente einmal, als
C#-Klasse: Der Server rendert sie zu HTML, der Build kompiliert dieselbe Klasse für den Browser nach
JavaScript, und eine experimentelle Engine, [Photon](Photon-de), kann sie als native Anwendung auf
Desktop und Mobilgeräten zeichnen. Es gibt kein JavaScript, kein CSS und keine Markup-Sprache zu
schreiben, und nichts zu installieren außer dem .NET SDK.

Eine Seite ist eine C#-Klasse:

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

`_count` ist der Zustand der Seite, `Build` beschreibt, was die Seite zeigt, und `SetState` ändert
den Zustand und zeigt die Seite erneut. Der Rest dieser Dokumentation baut darauf auf.

## Probieren Sie es zuerst aus

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)**: Schreiben Sie eine Komponente
in C#, drücken Sie Run und sehen Sie zu, wie sie rendert. Derselbe Compiler, den Ihr Build verwendet,
kompiliert sie, also ist das, was Sie sehen, das, was das Framework tut. Nichts zu installieren.

Die Website selbst, **[ui.equantic.tech](https://ui.equantic.tech)**, ist eine eQuantic.UI-Anwendung,
gebaut aus den Paketen auf nuget.org.

## Wo Sie anfangen

Lesen Sie diese Seiten beim ersten Mal der Reihe nach. Jede baut auf der vorherigen auf:

1. [Erste Schritte](GettingStarted-de): eine Anwendung erstellen, starten und den Code lesen, den
   Ihnen die Vorlage mitgibt.
2. [Tutorial](Tutorial-de): eine Aufgabenliste mit Anmeldung bauen, Schritt für Schritt.
3. [Deklarative Oberfläche](DeclarativeSurface-de): wie ein Bildschirm geschrieben wird, mit
   `Column`, `Row`, `Text`, `Button` und Ihren eigenen Komponenten.
4. [Komponenten](Components-de): die Komponentenbibliothek.
5. [Design System](DesignSystem-de) und [Styling](Styling-de): der Anwendung ein Theme geben und eine
   Box stylen.
6. [Formulare](Forms-de): Felder, Validierung und Absenden.
7. [Wo Ihr Code läuft](WhereCodeRuns-de): was im Browser läuft, und was auf dem Server.
8. [Routen und Navigation](Routing-de): Seiten, Links, und der Weg von einer zur anderen.
9. [Server-Integration](ServerIntegration-de): Daten vom Server mit Server Actions, und
   Konfiguration.
10. [Sicherheit](Security-de) und [Anmeldung](SignIn-de): wer eine Seite öffnen und eine Action
   aufrufen darf, und die Seite, auf der man sich anmeldet.
11. [Komponententests](Testing-de): eine Komponente ohne Browser testen.
12. [Deployment](Deploy-de): die Anwendung veröffentlichen und auf einem Server betreiben.

Die Seitenleiste hält diese Reihenfolge ein, danach kommen die Abschnitte, die Sie öffnen, wenn Sie
sie brauchen: **So funktioniert es** (die Architektur, und was einmal schreiben bedeutet),
**Referenz** (das C#, das der Browser ausführt, jede Build-Diagnose und die spezialisierten
Komponenten), **Weitere Ziele** (native Anwendungen mit Photon, und E-Mail), **Interna** (wie der
Compiler und die Runtime gebaut sind) und **Releases** (was jede Version gebracht hat, was sie von
Ihrem Code verlangt und was als Nächstes kommt).

## Wo Ihr Code läuft

Gut zu wissen ab der ersten Seite: Die Felder einer Seite, ihr `Build` und ihre Handler laufen im
**Browser**, kompiliert aus Ihrem C#. Code, der auf dem Server bleiben muss (eine Datenbank, eine
Datei, ein Geheimnis), gehört in eine mit `[ServerAction]` markierte Methode, die die Seite mit
`await` aufruft, als wäre sie lokal. [Erste Schritte](GettingStarted-de#wo-ihr-code-läuft) zeigt
eine, und [Unterstützte C#-Features](SupportedFeatures-de) und [Diagnose](Diagnostics-de) sagen, was
der Browser ausführen kann und was den Build scheitern lässt.

[Wo Ihr Code läuft](WhereCodeRuns-de) erzählt das Ganze, mit einem Glossar der Begriffe, die die
Dokumentation dafür verwendet.

## Versionsmarken

Ein Feature, das mit einer neueren Version kam, sagt das unter seiner Überschrift, etwa als *Seit
**0.2.0-preview.7***. Ein Abschnitt ohne Marke ist älter als die Marken, nicht als das Feature.

Auf der Dokumentations-Website heftet das Versionsmenü oben jede Seite an die Version, die Sie
wählen. Nichts verschwindet: Jeder Abschnitt, der nach dieser Version kam, sagt, welche Version ihn
bringt, sodass ein einziges Lesen zeigt, was Ihre Version hat und was ein Upgrade hinzufügen würde.
Das [Changelog](Changelog) listet jede Version auf, und [Upgrade](Upgrading), was jede davon von
Ihnen zu ändern verlangt.

## Für Mitwirkende

Versionsmarken werden aus git abgeleitet, nie aus dem Gedächtnis geschrieben:

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # der Commit, der es hinzufügte
git tag --contains $c --sort=v:refname | head -1                        # die erste Version damit
```

Jede Marke wird **zweimal** geschrieben, und das ist Absicht. Die kursive Zeile ist für den, der dies
auf GitHub liest; der HTML-Kommentar daneben ist dieselbe Tatsache in einer Form, auf die eine
Maschine filtern kann, und er ist hier unsichtbar:

```markdown
*Seit **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` ist das, WORAUS die Version abgeleitet wurde, damit die nächste Person die beiden Befehle von
oben gegen dieselbe Sache erneut laufen lassen kann, statt der Zahl zu vertrauen. `src` grenzt die
Suche ein, wenn der Name nicht eindeutig ist, und `note` ersetzt `symbol`, wenn kein einzelnes Symbol
die Antwort festnagelt.

Wo die Marke steht, bestimmt, was sie abdeckt:

- **Unter einer Überschrift** deckt sie diesen Abschnitt ab, bis zur nächsten Überschrift gleicher
  oder höherer Ebene. Sie ist das Erste unter der Überschrift, und die einzige Marke dort.
- **Vor jeder Überschrift** deckt sie die ganze Seite ab, und so sagt eine Seite, die es in einer
  älteren Version noch nicht gab, genau das. `Storage`, `Analytics`, `Markdown` und `Mermaid` tun
  das heute.
- **`<!-- eq:releases -->` vor jeder Überschrift** macht jede `## <version>`-Überschrift zur Marke
  ihres eigenen Abschnitts, ohne kursive Zeile, da die Überschrift die Version schon nennt. Nur das
  [Changelog](Changelog) verwendet das, und ein Test bricht den Build, wenn das Changelog keinen
  Eintrag für die Version hat, aus der die Website gebaut wird.

Was eine spätere Version einem Abschnitt hinzufügt, ist ein eigener Unterabschnitt mit eigener
Überschrift und eigener Marke, und der ältere Text bleibt darüber, wie er war. Die Website gibt den
ganzen Abschnitt der letzten Marke darin, wo immer sie steht, also sagt eine Marke in der Mitte einem
Leser einer älteren Version, dass der Text darüber nicht in seiner ist. Ein Test liest jede Seite in
jeder Sprache und bricht den Build, wobei er jede Marke nennt, die anderswo steht.

Die Website liest sie; ein Test bricht den Build, wenn der Kommentar und die kursive Zeile sich
widersprechen. Marken, die mitten in einem Satz oder in einer Tabellenzelle stehen, sind reine Prosa,
und darauf filtert noch nichts.

Der [`docs/`](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md)-Index des Repositorys
bewahrt die Architektur-Audits und die laufenden Pläne auf.
