# Performance und Optimierung

> 🌐 Diese Seite auf: [English](Performance) · [Português](Performance-pt-BR) · [Español](Performance-es) · [Français](Performance-fr) · **Deutsch**

Der Schwerpunkt von **eQuantic.UI** liegt darauf, eine Single-Page-Application-Erfahrung (SPA) mit minimalem Mehraufwand zu liefern und dabei die Kraft von C# zu nutzen, um hochoptimierten Frontend-Code zu erzeugen.

## 🚀 Reconciliation und virtuelles DOM

Das virtuelle DOM-System wurde entworfen, um effizient zu sein und Zustandsänderungen vorauszusehen.

### Diffing-Strategie (Keyed-LIS-Algorithmus)

Der Reconciliation-Algorithmus nutzt eine effiziente **Keyed-Diffing**-Strategie auf Basis des Algorithmus der **längsten aufsteigenden Teilfolge (LIS)**.

- **Die Key-Eigenschaft**: Die Eigenschaft `key` identifiziert Elemente über Renderings hinweg. Elemente mit demselben Key werden wiederverwendet und an ihrem Platz aktualisiert.
- **LIS-Optimierung**: Werden Elemente neu geordnet, berechnet der Algorithmus die längste aufsteigende Teilfolge, um DOM-Bewegungen zu minimieren. Nur Elemente außerhalb der LIS müssen bewegt werden.
- **Präfix-/Suffix-Optimierung**: Gemeinsame Präfixe und Suffixe werden zuerst und ohne komplexes Diffing verarbeitet, was die Performance typischer Listenoperationen verbessert (hinten anfügen, vorn anfügen).
- **Speichereffizienz**: Unbewegte Elemente behalten ihren Browserzustand (Eingabefokus, Scrollposition usw.).

## 🧠 Ressourcenverwaltung (Speicherverwaltung)

Speicherlecks werden durch den klugen Einsatz schwacher Referenzen und automatischer Aufräumarbeit gemildert.

### Verfolgung von Event-Listenern

Event-Listener werden mit `WeakMap<HTMLElement, Map<string, EventHandler>>` verfolgt.

- **Schwache Referenzen**: `WeakMap` erlaubt dem Garbage Collector, DOM-Elemente einzusammeln, wenn sie aus dem Baum entfernt werden, selbst wenn das Framework noch interne Referenzen auf ihre Handler hält.
- **Automatisches Aufräumen**: Beim Entfernen einer Komponente versucht der Reconciler, die Listener ausdrücklich abzuklemmen, aber die `WeakMap` dient als Sicherheitsnetz gegen Lecks in komplexen Lebenszyklen.

## 📦 Bündelung und Laden

### Hybride Strategie mit Bun

Das SDK nutzt eine eingebettete **Bun**-Binary, um die endgültige Ausgabe zu verarbeiten.

- **Build-Performance**: Bun verarbeitet TS-/JS-Dateien bis zu zehnmal schneller als Werkzeuge auf Node.js-Basis.
- **Tree-Shaking**: Toter Code wird beim Build automatisch entfernt.
- **Minifizierung**: Skripte werden komprimiert ausgeliefert.

### Atomares CSS, auf beiden Seiten gleich benannt

Ein Style ist ein abstrakter C#-Wert (`BoxStyle`, Layout-Props, Rollen), nie CSS. Der Web-Realisierer
verwandelt jede Eigenschaft in eine deduplizierte ATOMARE Klasse, benannt nach einem Hash des Wertes
(dieselbe FNV-Regel auf dem Server (`StyleAtomizer`) und im Browser (`style-atomizer.ts`)), sodass
das Markup, das SSR schrieb, und der Baum, den der Client baut, eine Klasse für einen Style nennen,
und die Hydration nichts umschreibt.

- **Eine Regel je unterschiedlichem Wert**: Hundert Karten mit einem Style teilen seine Klassen,
  statt hundert Inline-Style-Strings zu wiederholen.
- **Kein Stylesheet zu holen**: Der Server schreibt die Regeln, die eine Seite nutzt, in die Seite
  selbst (`<style id="eq-atomic">`), und der Browser fügt dieser Seite beim ersten Mal, wenn sein
  Baum eine Klasse braucht, die die Seite nicht hatte, eine Regel hinzu.
- **Kein Layout-Sprung durch das Styling**: Die Klassen, die der Server gerendert hat, sind die, die
  der Client behält.

### Code-Splitting

- **Chunks je Seite**: Jede Seite ist ihr eigenes Modul, das der Boot bei der ersten Navigation dorthin importiert, und was zwei oder mehr Seiten teilen, ist ein Chunk, den bun einmal heraustrennt. Der Nutzer lädt nur, was für die aktuelle Route nötig ist. Das Dokument lädt die Module, die seine Seite erreicht, vorab, also holt ein erster Aufruf seinen ganzen Graphen auf einmal statt Import für Import.
- **Lazy Loading**: Komplexe Komponenten und Bibliotheken können bei Bedarf geladen werden.

### Was eine Seite herunterlädt, gemessen

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Gemessen am 2026-12-12 auf `main` bei `b0bda507e`. Die Runtime, die eine Seite zuerst lädt, ist ihr Kern, `runtime.js`
und die Chunks, die es statisch importiert; jede Datei wird einzeln gemessen und die Größen addiert (roh, `gzip -9`,
`brotli -q 11`):

| | Dateien | Roh | gzip | Brotli |
|---|---:|---:|---:|---:|
| `runtime.js`, wie 0.2.0-preview.80 es veröffentlichte, mit der ganzen Komponentenbibliothek darin | 1 | 1,735,683 | 425,369 | 336,697 |
| Der Kern auf `main` | 7 | 574,475 | 179,689 | 155,027 |

Das sind 58 % weniger in gzip. Zwei Änderungen machten den größten Teil aus: jede lokale Variable kurz umbenannt,
während jede Klasse und Funktion ihren Namen behält (61,543 Bytes gzip), und die Komponentenbibliothek, die den Kern
verließ (185,792), sodass eine Komponente ein Modul ist, das eine Seite dort herunterlädt, wo sie es erreicht.

Was jede Seite des Dashboard-Samples herunterlädt, in Release gebaut und in Production ausgeliefert, gemessen mit
`scripts/measure-page-downloads.py`, das den statischen Imports folgt, denen ein Browser folgt, und jedes Modul so holt,
wie der Server es ausliefert. Bytes gzip, in Klammern die Zahl der Module:

| Seite | Erster Aufruf vorher | Erster Aufruf auf `main` | Ankunft von `/` vorher | Ankunft von `/` auf `main` |
|---|---:|---:|---:|---:|
| `/` | 551,102 (4) | 323,601 (65) | — | — |
| `/code` | 549,662 (4) | 402,433 (50) | 8,787 (1) | 129,260 (20) |
| `/sheet` | 542,112 (4) | 437,683 (52) | 1,237 (1) | 164,730 (23) |
| `/markdown` | 543,571 (4) | 316,956 (64) | 2,696 (1) | 40,880 (29) |
| `/azulejo` | 548,063 (6) | 279,171 (30) | 7,188 (3) | 6,218 (1) |

„Vorher" ist `main` bei `147d61f9a`, bevor die Bibliothek den Kern verließ. Ein erster Aufruf ist 19 % bis 49 % leichter.
Die Ankunft auf einer Seite, die eine Engine baut, kostet mehr als vorher, weil die Startseite nicht die ganze
Bibliothek im Voraus herunterlädt, und ein Besuch, der `/` und dann `/sheet` öffnet, lädt insgesamt immer noch weniger
herunter (488,331 Bytes) als `/` allein vorher. Jeder Schritt seit 0.2.0-preview.80, die rohen und die Brotli-Größen
und wie man die Messung wiederholt, stehen in [docs/SERVED-RUNTIME-GROWTH.md](https://github.com/eQuantic/equantic-ui/blob/main/docs/SERVED-RUNTIME-GROWTH.md#measured-again-after-2196-2240) des Repositorys.

#### Einmal komprimiert, beim Bauen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PublishedCopies" src="src/eQuantic.UI.Server" -->

Die Runtime und die Module einer veröffentlichten App gehen als Kopie hinaus, die beim Bauen komprimiert wurde, in
Brotli oder in gzip auf der besten Stufe, und nichts komprimiert sie für eine Anfrage noch einmal. Die App schreibt
nichts dafür. Die 23 Module, die `/` der Benchmark-App lädt, veröffentlicht und in Production auf Kestrel ausgeliefert
(Bytes):

| Der Browser nimmt | Beim Antworten komprimiert | Einmal komprimiert |
|---|---:|---:|
| Brotli | 212,569 | 180,830 |
| gzip | 292,793 | 210,259 |

Ein Modul wird erst dann mit einer Kopie beantwortet, wenn der Server gelesen hat, dass sie die Kopie dieses Moduls ist.
Ein Modul, das in einem veröffentlichten Ordner ersetzt wurde, wird beim Antworten komprimiert, sodass der Browser nie
den Code der Datei ausführt, die vorher dort lag.

### Was das Dokument einer Seite trägt

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Das Dokument einer Seite antwortet einem Besucher. Es trägt, was nur diese Seite hat: ihr Markup, die atomaren Regeln, die
dieses Markup nennt, ihren Zustand für die Hydration und ihre Texte. Die Daten eines Themes, das die Runtime nicht
schon mitbringt, sind eine Datei, die der Browser einmal lädt und behält. Das Stylesheet der Shell (der Rahmen,
die Schriften und das Stylesheet des Themes) bleibt im Dokument, also wartet das erste Zeichnen auf nichts. Was jede Box und jedes
Steuerelement gleich deklariert, ist eine Klasse ihrer Art (`eq-box`, `eq-press`) statt zwei oder sieben atomarer an
jedem, und die Nonce wird nur geschrieben, wo eine Richtlinie sie liest.

Die Dokumente der Benchmark-App, in Production ausgeliefert (Bytes, unkomprimiert):

| Route | 0.3.0-preview.1 | 0.3.0-preview.2 | verlinkt, spätere Seiten | Blazor Server |
|---|---:|---:|---:|---:|
| `/` | 138,492 | 112,857 | 97,292 | 29,937 |
| `/grid` | 1,609,146 | 1,312,925 | 1,297,360 | 333,822 |
| `/form` | 56,721 | 40,368 | 24,803 | 7,495 |

Jedes Dokument trägt das Stylesheet der Shell (hier 15,565 Bytes), also wartet das erste Zeichnen auf keine weitere
Anfrage: Im schwachen 4G des Benchmarks machte ein verlinktes Stylesheet das erste Zeichnen einer kalten Seite etwa
doppelt so spät. Eine App, die `UseLinkedShellStylesheet()` aufruft, spart diese Bytes auf jeder Seite nach der
ersten, die die Datei aus dem Cache des Browsers verlinkt, um den Preis eines Cookies (siehe [ServerIntegration](ServerIntegration-de#htmlshelloptions)).

Was bleibt, sind vor allem die atomaren Klassen des Markups: Eine Box nennt eine Klasse pro Deklaration,
und auf `/grid` sind das drei Viertel des Markups. Jede Route des Dashboard-Samples hat die Größe ihres
Dokuments im Repository festgehalten, und die Suite schlägt fehl, wenn eines darüber wächst
(`DocumentBudgetTests`).

#### Komprimiert, wenn nichts darin dem Besucher gehört

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnonymousAnswerCompression" src="src/eQuantic.UI.Server" -->

Ein Dokument geht für eine Anfrage, die keine Anmeldedaten trägt, die eines Crawlers oder eines nicht angemeldeten
Besuchers, komprimiert hinaus, und unverändert für eine, die welche trägt ([ConfigureCompression](ServerIntegration-de#configurecompression)).
Die Dokumente der Benchmark-App auf der Leitung, in Production auf Kestrel ausgeliefert (Bytes):

| Route | Unverändert | Brotli | gzip |
|---|---:|---:|---:|
| `/` | 111,514 | 10,866 | 15,762 |
| `/grid` | 1,311,582 | 57,444 | 99,608 |
| `/form` | 39,025 | 8,553 | 11,644 |

Ein angemeldeter Besucher erhält weiter die erste Spalte. Brotli wird mit Qualität 4 geschrieben: Mit Qualität 1, in den
Stücken von etwa 4 KB gefüttert, die die Antwortkompression von ASP.NET Core schreibt, ging `/` mit 21,147 Bytes hinaus
und `/grid` mit 209,987, mehr als mit gzip, und jeder Browser nimmt Brotli zuerst.
