# Debugging und Entwicklungswerkzeuge

> 🌐 Diese Seite auf: [English](Debug) · [Português](Debug-pt-BR) · [Español](Debug-es) · [Français](Debug-fr) · **Deutsch**

eQuantic.UI stellt professionelle Debugging-Werkzeuge bereit, ähnlich denen von Next.js, mit Funktionen nur für die Entwicklung, die dir helfen, Probleme schnell zu finden und zu beheben.

## 🔍 Erkennung des Entwicklungsmodus

Das Framework erkennt die Umgebung automatisch über `IWebHostEnvironment.IsDevelopment()` und macht sie dem Browser bekannt über:

```javascript
window.__EQ_DEV__; // true in development, false in production
```

Alle Entwicklungswerkzeuge werden abhängig von diesem Flag geladen.

## 📝 Logger-System

Der Logger bietet eine einheitliche, mit Präfix versehene Protokollierung, die nur im Entwicklungsmodus ausgegeben wird. Er gehört der Runtime selbst (`src/utils/logger.ts`): Die Runtime exportiert ihn nicht, er dient also dem Code innerhalb der Runtime, nicht einer App.

### Verwendung

```typescript
import { logger } from "./utils/logger";   // im Quellcode der Runtime selbst

// Nur Entwicklung (in der Produktion stumm)
logger.debug("Component state:", state);
logger.info("API call completed");

// Protokolliert immer (auch in der Produktion)
logger.warn("Deprecated API used");
logger.error("Failed to load data:", error);
```

### Protokollstufen

| Methode   | Ausgabe       | Produktion  | Präfix          |
| --------- | ------------- | ----------- | --------------- |
| `debug()` | Console debug | ❌ Stumm     | `[eQuantic.UI]` |
| `info()`  | Console info  | ❌ Stumm     | `[eQuantic.UI]` |
| `warn()`  | Console warn  | ✅ Immer     | `[eQuantic.UI]` |
| `error()` | Console error | ✅ Immer     | `[eQuantic.UI]` |

### Protokolle filtern

In den DevTools des Browsers kannst du nach dem Präfix filtern:

```
[eQuantic.UI]
```

### Implementierung

Der Logger ist in `src/eQuantic.UI.Runtime/src/utils/logger.ts` implementiert:

```typescript
const isDev = typeof window !== "undefined" && window.__EQ_DEV__;

export const logger = {
  debug(...args: any[]) {
    if (isDev) console.debug("[eQuantic.UI]", ...args);
  },

  info(...args: any[]) {
    if (isDev) console.info("[eQuantic.UI]", ...args);
  },

  warn(...args: any[]) {
    console.warn("[eQuantic.UI]", ...args);
  },

  error(...args: any[]) {
    console.error("[eQuantic.UI]", ...args);
  },
};
```

## 🚨 Fehlerüberlagerung

In Development öffnet eine Ausnahme, die nichts abfängt, eine Vollbild-Überlagerung im Browser, in der
einzigen Sprache, in der die App geschrieben ist: jeder Frame ihres Aufrufstapels ist C#, oder er wird
als der des SDK benannt (*Seit 0.2.0-preview.66*).

### Was sie zeigt

- **Der Titel sagt, was ausgelöst wurde**: eine Ausnahme, die nichts abgefangen hat, ist ein
  **Unhandled Runtime Error**, und eine, die eine asynchrone Methode ausgelöst hat, ohne dass etwas auf
  sie gewartet hätte, sagt das unter der Meldung.
- **Ein Frame deiner App ist ihr C#**: die Datei und die Zeile, zu der die Map ihres Moduls führt, mit
  dem C# um den ersten herum als Codekontext. Ein Modul, das ohne Map gebaut wurde (eine andere
  Konfiguration als Debug, oder `EQuanticSourceMaps` auf `none`), wird nach seinem C#-Typ benannt, ohne
  Zeile.
- **Ein Frame im SDK wird als der des SDK benannt**: nach der Datei und der Zeile des eigenen C# des
  SDK, wo das C# des SDK in seine Runtime transpiliert wurde
  (`eQuantic.UI.Sheet/Editing/SheetController.cs:412`), und sonst nach dem Modul der Runtime
  (`eQuantic.UI runtime › shared/lowering`). Diese Frames erscheinen abgeblendet und tragen das Etikett
  `eQuantic.UI`.
- **Ein Frame eines Skripts, das die Seite nicht geschrieben hat** (eine Browsererweiterung, ein
  Tag-Manager), wird nach seinem Host benannt und trägt das Etikett *outside the app*.
- **Kein Frame wird als JavaScript gezeigt**: der Aufrufstapel erscheint, sobald seine Frames benannt
  sind, und eine Map, die sich nicht lesen lässt, lässt den Frame nach seinem Besitzer benannt, nie an
  einer Position eines Skripts.

### Wenn der Fehler beim SDK liegt

Wenn der Frame, der den Fehler ausgelöst hat, der des SDK ist, sagt die Überlagerung das über dem
Aufrufstapel:

- Ohne einen Frame deiner App auf dem Stapel liegt der Fehler beim SDK, nicht bei deiner App.
- Mit einem nennt die Überlagerung ihn (`your code at Pages/Home.cs:12`) als den Aufruf, den du zuerst
  prüfen solltest: ein Member des SDK, dem etwas übergeben wird, das er nicht annehmen kann, löst im SDK
  aus. Ist dieser Aufruf richtig, liegt der Fehler beim SDK.

In beiden Fällen bietet sie **Copy report** und **Open an issue** an. Der Bericht enthält die Meldung,
die Version des SDK, den Pfad der Seite (ohne ihre Query), den Browser und jeden Frame so, wie die
Überlagerung ihn benennt: füge ihn in das Issue ein.

### Wann sie sich öffnet

- Nur in Development (`ASPNETCORE_ENVIRONMENT=Development`): eine Seite, die in einer anderen Umgebung
  ausgeliefert wird, installiert sie nie.
- Für eine Ausnahme, die nichts abgefangen hat, und für eine, die eine asynchrone Methode ausgelöst
  hat, ohne dass etwas auf sie gewartet hätte.
- Nicht für den Hinweis `ResizeObserver loop completed with undelivered notifications` des Browsers,
  den eine Größenänderung des Fensters auslösen kann und der weder ein Fehler der App noch des SDK ist.

`Esc` oder **Dismiss** schließen sie, und der nächste Fehler öffnet sie wieder.

### Was das möglich macht

Die Runtime des SDK trägt eine eigene Map, die beim Bündeln der Runtime geschrieben wird: was das SDK
aus seinem C# transpiliert hat, führt zu diesem C#, der Rest zum Modul der Runtime. Sie benennt die
Dateien des SDK nach ihrem Ort im Quellbaum des SDK, trägt den Text keiner davon, und der Server liefert
sie unter `/_equantic/runtime.js.map` nur in Development aus. Die Module deiner App bildet dein eigener
Build ab, wie [Source Maps](#source-maps) weiter unten beschreibt.

## 🛠️ Komponenten debuggen

### DevTools des Browsers

Ein Debug-Build schreibt neben jedes Modul eine Source Map, von ihm verlinkt und mit dem C#, aus dem
das Modul kam, sodass der Debugger des Browsers das C# selbst zeigt.

**Chrome DevTools:**

1. Öffne die DevTools (F12)
2. Gehe zum Tab **Sources**
3. Finde die C#-Datei im Baum, benannt nach ihrem Pfad innerhalb des Projekts (`Pages/Home.cs`), nie nach dem der Build-Maschine
4. Setze Haltepunkte direkt in der C#-Quelle
5. Untersuche Zustand, Props und lokale Variablen

### Source Maps

Was die Karte eines Moduls trägt, ist die Eigenschaft `EQuanticSourceMaps`, und ihre Vorgabe folgt
der Konfiguration:

| `EQuanticSourceMaps` | Vorgabe für | Was der Build schreibt |
| --- | --- | --- |
| `full` | Debug | eine Karte neben jedem Modul, von ihm verlinkt, mit dem C# darin, für den Debugger des Browsers |
| `external` | (ausdrücklich zu wählen) | eine Karte ohne das C# und ohne den Link, für einen Fehlerberichter, der Karten selbst hochlädt; buns `debugId` bleibt erhalten |
| `none` | jede andere Konfiguration | keine Karte, und kein Link |

Eine Karte mit dem C# darin ist die Quelle der Komponente, der Körper eines `[ServerAction]`
eingeschlossen, und der Ausgabeordner ist ein Web-Root: darum schreibt nur Debug eine. Was die
Eigenschaft auch sagt, eine Veröffentlichung nimmt keine Karte aus der Ausgabe des Compilers. Um
Karten für einen bereitgestellten Build zu behalten, schreibe sie ohne das C#:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <EQuanticSourceMaps>external</EQuanticSourceMaps>
</PropertyGroup>
```

eqc setzt jede Karte selbst zusammen, in C#, ohne dass etwas installiert ist: bun bildet das
JavaScript auf das TypeScript ab, das eqc geschrieben hat, eqcs eigene V3-Karte führt von diesem
TypeScript zum C#, und die beiden werden eine Karte von dem JavaScript, das der Browser ausführt, zum
C#. Ihre Quellen werden relativ zur Karte und innerhalb des Projekts benannt, sodass ein Debugger den
eigenen Pfad des Projekts zeigt; eine Datei von außerhalb des Projekts (die Quellen eines Pakets im
NuGet-Cache) wird allein nach ihrem Dateinamen benannt. Ein Modul, das aus mehr als einer Datei
geschrieben ist, benennt jede davon, mit ihrem eigenen C#: eine Klasse, die den Default nimmt, den
eine Schnittstelle liefert, führt die Zeilen des Defaults zur Datei der Schnittstelle, wo der
Debugger sie zeigt (*Seit 0.2.0-preview.60*). Eine Karte ist JSON, was das C# auch enthält, ein
Seitenvorschub oder jedes andere Steuerzeichen in einem Kommentar eingeschlossen (*Seit
0.2.0-preview.60*). Eine `full`-Karte, gekürzt:

```json
{
  "version": 3,
  "sources": ["../../Pages/Home.cs"],
  "sourcesContent": ["…the C# of Pages/Home.cs…"],
  "mappings": "AAAA;AACA;..."
}
```

Jede Anweisung hat ein eigenes Segment (*Seit 0.2.0-preview.58*): ein Rahmen oder ein Haltepunkt
landet auf der C#-Anweisung, die geworfen hat oder auf der er gesetzt wurde, nicht auf der ersten
Zeile ihrer Methode. Eine Zeile, die der Compiler von sich aus schreibt, gehört zu der Anweisung, die
sie erzeugt hat: das `else if` eines Muster-Switch bildet auf sein `case` ab, das Dispose eines
`using` auf das `using`, die Bedingung eines `do` auf sich selbst, und die Anweisungen einer lokalen
Funktion und der Ausdruck eines Mitglieds mit Ausdruckskörper auf ihre eigenen Zeilen. Der Block
einer Lambda bildet ebenfalls Anweisung für Anweisung ab (*Seit 0.2.0-preview.60*), und was dem Block
auf seiner Schlusszeile folgt, bildet wieder auf die Anweisung ab. Das gilt für eine Lambda, die an
eine Instanz- oder statische Methode der App selbst übergeben wird, an eine eigene Methode einer
Liste (`ForEach`, `Find`, `Exists`…) oder an `Where`, `Select`, `Any`, `All`, `Aggregate` und die
anderen LINQ-Operatoren, die als eine Gestalt geschrieben sind, für eine in einem Sammlungsausdruck
(`children: [ … ]`), und für eine, die von einer lokalen Variable, einer lokalen Funktion oder einem
`delegate` gehalten wird; und seit derselben Version für eine innerhalb eines Mitglieds mit
Ausdruckskörper, einer Objekterzeugung, eines Objekt- oder Sammlungsinitialisierers oder eines
anonymen Objekts. Jede Anweisung eines Körpers mit einem `out`- oder `ref`-Parameter bildet ebenfalls
auf ihre eigene Zeile ab. Dieser Körper läuft innerhalb einer Pfeilfunktion, die der Compiler
hinzufügt, also hat ein im Browser gelesener Stapel einen Rahmen mehr als .NETs zwischen dem Werfen
und dem Aufrufer. Anderswo bildet der Block einer Lambda vorerst auf die Anweisung ab, die ihn hält:
an eine Erweiterungsmethode, an einen Delegaten oder über `?.` übergeben, an `First`, `Count`, `Sum`,
`OrderBy`, `GroupBy` und die anderen Operatoren mit eigener Übersetzung gegeben.

Das erlaubt dir:

- Haltepunkte in C#-Code zu setzen
- Durch C#-Logik zu schreiten
- C#-Variablennamen zu untersuchen
- Ursprüngliche Zeilennummern in Aufrufstapeln zu sehen

### Komponenteninspektion

In Development legt die App-Shell drei Helfer auf `window.__EQ_DEBUG`; eine Seite, die in einer
anderen Umgebung ausgeliefert wird, hat keinen:

```typescript
// In der Konsole des Browsers
window.__EQ_DEBUG.getState();  // window.__INITIAL_STATE__: die Felder, die der Server gefüllt hat, eine Map pro Komponente
window.__EQ_DEBUG.getConfig(); // window.__EQ_CONFIG: die Konfiguration, die der Server der Seite übergeben hat
window.__EQ_DEBUG.reload();    // lädt die Seite neu
```

`getState()` antwortet `undefined` auf einer Seite, für die der Server nichts gefüllt hat. Kein Element
führt zu seiner Komponente zurück, also werden der aktuelle Zustand und die Props einer Komponente dort
gelesen, wo der Debugger anhält: Setze einen Haltepunkt in ihrem C#, wie [DevTools des Browsers](#devtools-des-browsers) oben beschreibt.

### Was der erste Ladevorgang mit dem HTML des Servers gemacht hat

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="__EQ_HYDRATION__" src="src/eQuantic.UI.Sdk/Resources" -->

Sobald eine Seite auf dem Bildschirm ist, schreibt die Runtime in `window.__EQ_HYDRATION__`, was ihr
erster Ladevorgang mit dem HTML des Servers gemacht hat. Lesen Sie es in der Konsole des Browsers,
wenn eine Seite beim Ausliefern richtig aussieht und einen Moment später falsch:

```js
window.__EQ_HYDRATION__
// { page: "Catalogue", routed: "Catalogue", hydrated: false,
//   drewOver: ["the client's tree did not match the server's markup"], warnings: [],
//   differences: [{ kind: "text", where: "main > p:nth-child(2)", server: "3 items", client: "4 items" }] }
```

- `page` ist die Seite, die der Server gezeichnet hat, und `routed` die, die der Router für die URL
  gewählt hat. Zwei verschiedene Namen heißen, dass Server und Browser bei der Route uneins sind.
- `hydrated` ist true, wenn der Browser das HTML des Servers übernommen hat, und false, wenn er die
  Seite darüber gezeichnet hat. `drewOver` sagt, warum.
- `differences` nennt jede Stelle, an der der Baum des Clients und das HTML des Servers Verschiedenes
  gesagt haben: einen Text, ein Attribut oder ein Element, das nur der Server geschrieben hat, mit
  dem Pfad dorthin.

Nichts in der Runtime liest den Eintrag zurück. [`HydrationAssert`](Testing-de#eine-seite-die-hydriert) liest ihn im Test einer
Seite und schlägt mit denselben Unterschieden fehl.

## 🧪 Testen und Debuggen

### Integrationstests mit Playwright

Zum Debuggen von Rendering-Problemen zwischen SSR und CSR:

```typescript
test("SSR matches CSR", async ({ page }) => {
  // Das HTML des SSR holen
  const ssrResponse = await page.goto("http://localhost:5000");
  const ssrHtml = await ssrResponse.text();

  // Auf die Hydration des CSR warten
  await page.waitForLoadState("networkidle");
  const csrHtml = await page.content();

  // Vergleichen
  expect(normalizeHtml(ssrHtml)).toBe(normalizeHtml(csrHtml));
});
```

### Debuggen auf der Serverseite

Debugge C#-Code normal mit Visual Studio oder VS Code:

1. Setze Haltepunkte in `.cs`-Dateien
2. Starte mit angehängtem Debugger: `dotnet run`
3. Haltepunkte werden erreicht bei:
   - Dem Rendern auf der Serverseite (SSR)
   - Den Aufrufen von Server Actions
   - Der Kompilierung von Komponenten

### Netzwerk-Debugging

Beobachte die Server Actions in den DevTools des Browsers:

1. Öffne den Tab **Network**
2. Filtere nach `_equantic/actions`
3. Untersuche:
   - Die Nutzlast der Anfrage (Methodenname, Argumente)
   - Die Daten der Antwort
   - Die Zeitangaben
   - Die Fehler (mit Aufrufstapeln)

### Debuggen des Asset-Anbieters

Wenn du `IRequireAssets` verwendest, prüfe, ob die Abhängigkeiten korrekt eingespeist werden:

1.  **Quelle untersuchen**: öffne im Browser „Seitenquelltext anzeigen“ und suche nach den Script- und Style-Tags.
2.  **Network-Tab**: prüfe, ob die externen URLs (z. B. CDNs) erfolgreich laden (Status 200).
3.  **Deduplizierung**: prüfe, dass mehrere Komponenten dasselbe Script nicht zweimal eingespeist haben.
4.  **Reihenfolge**: Stylesheets sollten für ein korrektes Rendern vor den Scripts erscheinen.

### Assets beim Rendern auf der Serverseite (SSR)

Wenn im anfänglichen HTML Assets fehlen:

1.  Prüfe, dass die Komponente `IRequireAssets` implementiert.
2.  Stelle sicher, dass `AddUI()` in `Program.cs` aufgerufen wird.
3.  Prüfe, ob die `AssetCollection` die Assets während des Renderdurchgangs korrekt sammelt.

## 📊 Performance-Debugging

### Performance zur Laufzeit

Die Runtime zeichnet keine eigenen Performance-Metriken auf, weder in Development noch in einer
anderen Umgebung: Es gibt keinen Schalter zum Einschalten und keine Tabelle zum Lesen. Profiliere eine
Seite mit den Werkzeugen des Browsers selbst, etwa dem **Performance**-Panel der Chrome DevTools.

### Performance des Builds

Beobachte die Kompilierzeiten:

```bash
dotnet build -v:detailed
```

Achte auf:

- Die Dauer des Targets `CompileEQuanticUI`
- Die Zahl der kompilierten Komponenten
- Die Zeit für die TypeScript-Erzeugung
- Die Zeit für das Bündeln mit Bun

## 🔧 Häufige Probleme

### runtime.js lädt nicht

**Symptom**: `boot()` wird nie ausgeführt, `GET /_equantic/runtime.js` gibt 404 zurück

**Lösung**: dem Browser antwortet der Server, nicht die Datei in `wwwroot/_equantic/`: `app.MapUI()` bildet `/_equantic/runtime.js` auf das Bundle ab, das die Assembly **eQuantic.UI.Server** einbettet. Ein 404 kommt entweder von diesem Endpunkt, dessen Antwort dann die Ressourcen benennt, die die Assembly tatsächlich trägt, oder von überhaupt keinem Endpunkt, prüfe also, dass `app.MapUI()` ausgeführt wird. Die eigene Kopie des Builds, `wwwroot/_equantic/runtime.js`, sind dieselben Bytes für die Werkzeuge, die die Module außerhalb eines Servers laden; das Target `CopyEQuanticRuntime` nimmt sie aus dem Server-Paket, und der Build scheitert mit „the served runtime was not found“, wenn es das nicht kann (siehe [Paketarchitektur](PackageArchitecture))

```bash
# The copy comes from the Server package (not the SDK's)
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/

# Force rebuild
dotnet clean
dotnet build -v:n
```

### Die Theme-Tokens fehlen im CSR

**Symptom**: das auf dem Server gerenderte HTML hat ein Theme, das Rendern auf der Clientseite nicht

**Ursache**: der Blob der Theme-Brücke wurde beim Start nicht übernommen

**Lösung**:

1. Prüfe, dass runtime.js vor den Skripten der Komponenten lädt
2. Suche in der Konsole des Browsers nach `[eQuantic.UI] Boot process started`
3. Untersuche `window.__EQ_THEME__` in der Konsole, es sollte das serialisierte Theme enthalten

### Die Source Maps funktionieren nicht

**Symptom**: der ursprüngliche C#-Code lässt sich in den DevTools des Browsers nicht debuggen

**Lösung**:

1. Baue in Debug, oder setze `EQuanticSourceMaps` auf `full`: ein Build in jeder anderen Konfiguration schreibt keine Karte, und eine `external`-Karte ist nicht von ihrem Modul verlinkt, also findet der Browser sie nicht von selbst
2. Prüfe, dass die `.map`-Dateien in `wwwroot/_equantic/` existieren
3. Aktiviere Source Maps in den Einstellungen der DevTools des Browsers
4. Leere den Cache des Browsers und baue neu
5. Ein Rahmen, der im TypeScript-Zwischenstand (`obj/eQuantic/ts/…`) stehen bleibt, kommt von einer Karte, die eqc nicht zusammensetzen konnte, und eqc meldet jede davon im Build-Protokoll („… leads to the TypeScript only“)

### Die Fehlerüberlagerung erscheint nicht

**Symptom**: eine Ausnahme erreicht die Konsole des Browsers, aber keine Überlagerung öffnet sich

**Prüfungen**:

1. Läuft die App in Development? Die Seite protokolliert dann `[eQuantic.UI] Running in DEVELOPMENT mode` in der Konsole.
2. Ist es der Hinweis `ResizeObserver loop` des Browsers? Die Überlagerung ignoriert ihn mit Absicht: er ist kein Fehler der App oder des SDK.
3. Der Aufrufstapel nennt deine Module, aber keine C#-Zeile: baue in Debug, oder setze `EQuanticSourceMaps` auf `full`.

## 🎯 Bewährte Vorgehensweisen

### Entwicklungsablauf

1. **Nutze den Logger freigebig**: füge während der Entwicklung Debug-Protokolle hinzu, sie sind in der Produktion kostenlos
2. **Teste beide Modi**: teste immer mit den Umgebungen `Development` und `Production`
3. **Beobachte das Netzwerk**: halte den Network-Tab der DevTools offen, um fehlgeschlagene Server Actions zu erwischen
4. **Source Maps kommen mit Debug**: ein Debug-Build schreibt sie (`EQuanticSourceMaps` ist dort `full`), es gibt also nichts zu aktivieren
5. **Nutze die Fehlerüberlagerung**: unterdrücke Fehler nicht, lass sie die Überlagerung zeigen

### Debuggen in der Produktion

Für Probleme in der Produktion:

1. **Serverprotokolle**: sieh in den Protokollen von ASP.NET Core nach Fehlern von Server Actions
2. **Browser-Konsole**: nur `warn`- und `error`-Protokolle erscheinen
3. **Sentry/AppInsights**: binde Dienste zur Fehlerverfolgung ein
4. **Source Maps**: eine Veröffentlichung liefert keine. Baue mit `EQuanticSourceMaps=external` und lade die Karten, die sie in `wwwroot/_equantic/` schreibt, zu deinem Fehler-Tracker hoch; serviere niemals eine `full`-Karte aus einem Web-Root, da sie die Quelle der Komponente ist

### Debugging-Checkliste

Bevor du Probleme meldest:

- [ ] Sieh in der Konsole des Browsers nach Fehlern
- [ ] Prüfe, dass `window.__EQ_DEV__` true (Entwicklung) oder false (Produktion) ist
- [ ] Bestätige, dass runtime.js lädt (Network-Tab)
- [ ] Prüfe den Blob der Theme-Brücke (`window.__EQ_THEME__`)
- [ ] Teste mit deaktiviertem Browser-Cache
- [ ] Versuche es im Inkognito- oder privaten Modus
- [ ] Vergleiche das HTML des SSR mit dem des CSR
- [ ] Sieh die Ausgabe von MSBuild nach Warnungen durch
- [ ] Prüfe, dass die NuGet-Pakete in den richtigen Versionen vorliegen

## 📚 Verwandte Dokumentation

- [Runtime-Architektur](Runtime): das Laufzeitsystem verstehen
- [Build-Ablauf](BuildFlow): wie Kompilierung und Bündelung funktionieren
- [Performance](Performance): Optimierungstechniken
