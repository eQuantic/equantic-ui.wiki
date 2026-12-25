# Runtime (TypeScript)

> 🌐 Diese Seite auf: [English](Runtime) · [Português](Runtime-pt-BR) · [Español](Runtime-es) · [Français](Runtime-fr) · **Deutsch**

Die **Runtime von eQuantic.UI** ist die Bibliothek, die die Anwendung im Browser zum Leben bringt. Sie hat die Aufgabe, den virtuellen Baum, den der kompilierte Code erzeugt, in echte DOM-Elemente zu verwandeln und auf Zustandsänderungen zu reagieren.

## 📦 Verteilung der Runtime

Die Runtime ist eine Menge von Modulen, in einem Bundle gebaut und zusammen ausgeliefert:

- **Der Kern**, `runtime.js` und die Chunks, die es statisch importiert, die jede Seite zuerst lädt: der Reconciler des virtuellen DOM und der Lebenszyklus der Komponenten, der reaktive Zustand, die Ereignisverfolgung mit WeakMap, die Brücke der Server Actions (RPC zwischen Client und Server) und der Service Provider (Dependency Injection).
- **Die Komponentenbibliothek**: jede Komponente, und jede Engine hinter einer (die des Code-Editors, die der Tabellenkalkulation, die der Masken), ist ein Modul derselben Menge, das eine Seite dort herunterlädt, wo ihr Modulgraph es erreicht, und sonst nie.
- **Die Entwicklungswerkzeuge**: der Logger und die Fehlerüberlagerung, in einem zweiten Einstieg, `runtime.dev.js`, der dieselben Chunks des Kerns importiert und den die Import-Map des Servers in Development und unter Hot Reload nennt, sodass eine Produktionsseite keines davon lädt.

Die Größe des Kerns ist ein Budget, das `ServedRuntimeBudgetTests` erzwingt (siehe [Build-Ablauf](BuildFlow-de)); was es bei jedem Schritt seit 0.2.0-preview.80 gemessen hat und was jede Seite herunterlädt, steht unter [Performance](Performance-de).

### Paketierung und Auslieferung

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Die Runtime reist im Paket, das sie ausliefert, **eQuantic.UI.Server**: der Server bettet die Menge ein und liefert sie
unter `/_equantic/runtime/<set hash>/` aus, wo die Import-Map der Seite den Kern als `@equantic/runtime` nennt, und er
trägt dieselben Dateien unter `tools/runtime/`, mit `runtime.modules.json`, dem Manifest, das sagt, welches Modul
welchen Namen exportiert. Das SDK kopiert diesen Ordner beim Build in das `wwwroot/_equantic/runtime/` der App (das
MSBuild-Target `EqCopyRuntime`), für die Werkzeuge, die die Module einer App außerhalb eines Servers laden, etwa
die Vorschau von VS Code; eine laufende App bekommt immer die eingebettete Menge.

**Build-Ablauf:**

```text
TypeScript-Quelle (src/eQuantic.UI.Runtime/src) + boot.ts und boot.dev.ts (src/eQuantic.UI.Sdk/Resources)
    ↓ Target BundleRuntime von eQuantic.UI.Server: eqc runtime-set, ein Build des eingebetteten bun mit --splitting, vor jedem Build
src/eQuantic.UI.Server/wwwroot/runtime/ (die Menge: runtime.js, runtime.dev.js, die Komponentenmodule, ihre Chunks, runtime.modules.json; ihr einziger Schreiber)
    ├─ eingebettet in eQuantic.UI.Server.dll → ausgeliefert unter /_equantic/runtime/<set hash>/
    ↓ Target CollectServedRuntime, beim Packen
eQuantic.UI.Server.nupkg/tools/runtime/
    ↓ das SDK löst es über $(PkgeQuantic_UI_Server) auf
    ↓ MSBuild-Target EqCopyRuntime
wwwroot/_equantic/runtime/ des Konsumenten (dieselben Dateien)
```

**Vorteile der Architektur:**

- ✅ **Ein Schreiber**: die Menge wird einmal geschrieben, vom Paket, das sie ausliefert; das SDK verweist nur darauf
- ✅ **Die Kopie ist die ausgelieferte Runtime**: was eine App in `wwwroot/_equantic/runtime/` findet, ist Byte für Byte, was der Server unter `/_equantic/runtime/<set hash>/` ausliefert
- ✅ **Keine Duplikate**: eine Kopie jedes Moduls, also hat jedes Modul einen Zustand
- ✅ **Null Abhängigkeiten**: Wer sie konsumiert, bekommt die Runtime automatisch, ohne Node.js und ohne npm

## ⏱️ Wann eine Zustandsänderung den Bildschirm erreicht

Ein `SetState` markiert, was sich ändert, und fordert ein Rendern an, und das Rendern läuft, wenn die Aufgabe endet,
die es angefordert hat, an deren Microtask-Kontrollpunkt: nachdem der Event-Handler zurückgekehrt ist und bevor der
Browser irgendetwas layoutet oder zeichnet. So zeigt das Bild, das auf einen Klick, einen Tastendruck oder die Antwort
einer Server Action folgt, schon das Ergebnis, wie Flutter in dem Bild baut, für das die Markierung gesetzt wurde, und
Blazor innerhalb des Ereignisses rendert.

- **Ein Rendern pro Aufgabe.** Alle `SetState` eines Handlers, und der Handler, die ein Ereignis erreicht, werden von
  einem einzigen Rendern gezeichnet.
- **Ein Rendern, das während eines Renderns angefordert wird, wartet auf das nächste Bild.** Ein `SetState` in einem
  `Build` wird im nächsten Animationsbild gezeichnet. Eine Aufgabe führt höchstens acht Renderdurchläufe aus, und der
  nächste wartet auf ein Bild, sodass ein Build, der nach jedem Schreiben erneut anfordert, im Takt der Bilder läuft
  und die Seite nie blockiert.
- **Ein verborgener Tab rendert weiter.** Ein Rendern, das auf ein Bild wartet, wartet auch auf einen Timer, weil ein
  Tab im Hintergrund keine Bilder bekommt, und was noch wartet, wird gezeichnet, sobald der Tab wieder angezeigt wird.

## 🔄 Der Reconciler

Anders als Frameworks, die das ganze DOM neu erzeugen, vergleicht der `Reconciler` von eQuantic.UI die aktuelle Seite mit der gewünschten neuen Fassung und wendet nur die minimal nötigen Änderungen an.

### Diffing-Algorithmus:

1. **Typvergleich**: Hat ein Knoten sein Tag gewechselt (etwa von `div` zu `span`), wird er vollständig ersetzt.
2. **Attribut-Aktualisierung**: Nur geänderte Attribute werden im DOM geändert.
3. **Verwaltung der Kinder**: Der Reconciler geht die Liste der Kinder rekursiv ab.

## 🗝️ Identität per Key

Der Reconciler unterstützt **Keyed Diffing** über die Eigenschaft `key`.

- Haben zwei Knoten an unterschiedlichen Positionen denselben Key, versteht das Framework, dass das Element bewegt wurde, und bewahrt den internen Zustand des Browsers (etwa die Cursorposition in einem Eingabefeld oder den Scrollzustand).

### Ein verschobenes Element behält seinen Fokus

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="function moveKept" src="src/eQuantic.UI.Runtime" -->

Ein Element, das der Reconciler verschiebt, behält seinen Fokus: Es wird mit `moveBefore` verschoben, wo der Browser
es anbietet, und sonst erhält das Element, das den Fokus hielt, ihn ohne Scrollen zurück. Ein Eintrag mit Schlüssel,
in dem die Person war, bleibt fokussiert, wenn ein Neuaufbau seine Liste umordnet. (#2500)

## 🧠 Verwaltung von Events und Speicher

Um Speicherlecks zu verhindern, nutzt die Runtime ein System zur Event-Verfolgung auf Basis von **WeakMap**.

### Vorteile von WeakMap:

- Event-Listener werden direkt dem `HTMLElement` zugeordnet.
- Wird ein Element aus dem DOM entfernt und gibt es keine Referenzen mehr darauf, kann der Garbage Collector des Browsers die Metadaten des Events automatisch aufräumen, was dafür sorgt, dass der Speicherverbrauch der Anwendung auch in langen Sitzungen stabil bleibt.

## 🎯 Zwei Event-Kontrakte, die man kennen sollte

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="EVENT_NAME_EXCEPTIONS" src="src/eQuantic.UI.Runtime" -->

Der Spiegel von `HtmlElement` senkt `on*`-Eigenschaften zu DOM-Event-Namen ab, mit der eigenen
Schreibweise des DOM dort, wo Kleinschreibung allein falsch ist: `OnDoubleClick` registriert
`dblclick` (die eine Abweichung der `EventNameMap` in C#: Ein `doubleclick`-Listener hängt sich
bestens an und feuert nie). Und `OnSubmit` zu setzen übernimmt den BESITZ des Absendens: Die Runtime
ruft `preventDefault()` auf, bevor sie aufruft, das wegnavigierende Absenden des Browsers läuft also
nie, und der Handler validiert und ruft stattdessen eine Server Action auf. Ein Formular, das das
native Absenden will, setzt einfach keinen Handler. `click` behält die Browser-Voreinstellungen, die
es immer hatte: Ein Klick auf ein Label muss weiterhin seine Checkbox umschalten.

## 🔒 Verwaltung des modalen Fokus

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="commitFocusTraps" src="src/eQuantic.UI.Runtime" -->

Modale Overlay-Ebenen kommen von beiden Erzeugern mit `role="dialog"`, `aria-modal`,
`tabindex="-1"` und einem `data-eq-trap`-Marker. Der Controller des Clients gleicht die Fallen gegen das DOM ab, sobald der Render-Manager geschrieben hat, was ein Reconciler-Durchgang erzeugt hat, im Microtask nach dem Schreiben: Eine Ebene, die auftauchte, notiert, wer sie aufgerufen hat, und nimmt nach dem
nächsten Frame den Fokus (eine Ebene, die aus `visibility:hidden` einblendet, ist nicht
fokussierbar, bis der Style landet); Tab und Umschalt+Tab kreisen darin, und eine
`focusin`-Wache holt zurück, was entkommt; eine Ebene, die nicht mehr markiert ist (entfernt,
montiert geschlossen, oder für ihre Ausgangsanimation umgehängt) gibt den Fokus an den Aufrufer
zurück, oder, wenn es ihn nicht mehr gibt, an das Steuerelement, das jetzt an seiner Stelle unter denen steht, die Tab unterhalb der Ebene erreicht (*Seit 0.2.0-preview.72*). Die Entdeckung über den Marker statt über den Pfad ist, was die beiden Erzeuger
byte-identisch hält.

Eine Ebene in einem adaptiven Arm, den das Fenster verbirgt, hält nichts fest: Der Controller fragt die Gates um
eine Ebene, wenn der Tab oder der Fokus ankommt, nach denselben Media-Bedingungen, die das CSS der Gates anwendet,
und die oberste Ebene, deren Arme alle auf dem Bildschirm sind, behält die Tastatur. Eine im kompakten Arm offen
gelassene Schublade überlässt der Seite die Tastatur, wenn das Fenster breiter wird, und nimmt sie zurück, sobald
ihr Arm wieder erscheint.

### Der Fokusmanager bewegt den Fokus einer Ebene

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeEarlyOpener" src="src/eQuantic.UI.Runtime" -->

Den Controller oben und sein `commitFocusTraps` gibt es nicht mehr. Nach jedem Schreiben liest der Fokusmanager des Browsers jede `data-eq-trap`-Ebene des Dokuments, und ob ihr Arm auf dem Bildschirm ist, und der transpilierte `FocusManager`, derselbe, den Photon ausführt, sagt, welches Steuerelement den Fokus nimmt und welches ihn zurückbekommt. Der Fokus geht im Frame nach dem Schreiben in eine Ebene, damit die Taste, die einen Dialog geöffnet hat, nicht dessen erstes Steuerelement drückt, und kommt im Schreiben selbst zurück. Eine Seite, die ein `Overlay` baut, hat das Modul des Managers in ihrem vorgeladenen Graphen. Eine Ebene in Markup, das das Lowering nicht geschrieben hat, fordert dieses Modul an, wenn sie sich öffnet, und hält den Fokus auf sich, bis es ankommt.

## 💧 Hydration (SSR)

Die Runtime unterstützt den Vorgang der "Hydration", bei dem sie die Kontrolle über HTML übernimmt, das der Server schon gerendert hat (SSR). Statt zu zerstören und neu zu erzeugen, hängt die Runtime nur die nötigen Event-Listener an die bestehenden Elemente, was ein augenblickliches erstes Laden sichert.

## 🔧 Entwicklungsmodus

Die Runtime erkennt die Umgebung über das Flag `window.__EQ_DEV__` (vom Server anhand von `IWebHostEnvironment.IsDevelopment()` gesetzt).

### Funktionen nur für die Entwicklung

#### Logger-System (`utils/logger.ts`)

Ein professionelles Logging-System, das nur im Entwicklungsmodus ausgibt:

```typescript
import { logger } from './utils/logger';

logger.debug('Boot process started');  // Nur in der Entwicklung
logger.info('Component rendered');     // Nur in der Entwicklung
logger.warn('Deprecated API used');    // Loggt immer
logger.error('Failed to load data');   // Loggt immer
```

Allen Logs wird `[eQuantic.UI]` vorangestellt, damit sie leicht zu filtern sind.

#### Fehler-Overlay (`dev/error-overlay.ts`)

Ein Fehler-Overlay im Stil von Next.js, das Laufzeitfehler in einer bildschirmfüllenden Oberfläche zeigt (nur in der Entwicklung):

- **Automatisches Einfangen**: unbehandelte Fehler und abgelehnte Promises
- **Stack Traces**: der vollständige Fehlerkontext mit Quellinformation
- **Tastaturunterstützung**: `Esc` drücken zum Schließen
- **Saubere UX**: ähnlich dem Fehler-Overlay von Next.js

Das Fehler-Overlay wird automatisch importiert und aktiviert, wenn `window.__EQ_DEV__ === true`.

### Produktionsmodus

In Produktionsbuilds:

- `logger.debug()` und `logger.info()` werden stillgelegt
- Das Fehler-Overlay wird nie geladen
- Nur `logger.warn()` und `logger.error()` geben auf die Konsole aus
- Minimaler Runtime-Mehraufwand: ein Kern, den jede Seite lädt, dessen gzip-Größe ein Budget ist, das die Suite erzwingt, und nur die Komponenten, die die Seite erreicht

## 🎨 Die Theme-Brücke

Das Theme der Anwendung ist typisiertes C# auf dem Server (`IAppTheme`, über `UseTheme` gewählt,
siehe [DesignSystem](DesignSystem-de)). Der Server serialisiert das gewählte Theme in
`window.__EQ_THEME__`, ein Skript, das die Seite vor dem Boot verlinkt (für das Theme von Photon, das die
Runtime schon mitbringt, wird nichts übertragen), und die Theme-Brücke der Runtime
(`shared/theme-bridge.ts`) übernimmt es beim Boot, sodass die Pixel des SSR und das Lowering des
Clients dieselben Tokens auflösen, und ein Hell-/Dunkel-Umschalten zur Laufzeit eine einzige
`color-scheme`-Deklaration umlegt.
