# Sicherheit und Server Actions

> 🌐 Diese Seite auf: [English](Security) · [Português](Security-pt-BR) · [Español](Security-es) · [Français](Security-fr) · **Deutsch**

eQuantic.UI erleichtert die Kommunikation zwischen Client und Server über **Server Actions** und stellt dabei sicher, dass diese Brücke von vornherein sicher ist.

## ⚡ Server Actions

Eine Server Action ist eine C#-Methode, die in einer Komponente definiert ist und direkt aus dem Browser aufgerufen werden kann. Der Compiler erzeugt die Aufrufbrücke (Fetch API) automatisch, und die Middleware des Servers löst die Ausführung auf.

### Beispiel:

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Logik, die nur auf dem Server läuft
    return await _users.Delete(userId);
}
```

### Wie lange der Browser wartet

Der Browser wartet 30 Sekunden auf eine Action und gibt den Aufruf dann auf: das `await` der Seite wirft
„Server action timed out“, obwohl der Server weiterläuft und die Arbeit beendet, es sei denn, die Action nimmt ein
`CancellationToken`, das der Server dann abbricht ([Eine Action anhalten](WhereCodeRuns-de#eine-action-anhalten)). Eine langsame, aber
begrenzte Action gibt ihre eigene Wartezeit in Sekunden an (*seit 0.2.0-preview.73*):

```csharp
[ServerAction(TimeoutSeconds = 120)]
public async Task<Report> BuildReport(int year) {
    // Ein Bericht, der ein oder zwei Minuten braucht
    return await _reports.Build(year);
}
```

Der Build liest den Wert als Konstante (`2 * 60` und eine `const` eingeschlossen), und der Aufruf gibt ihn
an den Browser weiter. 0 oder kein Wert behält die 30 Sekunden, und ein Wert unter 0 oder über 600 lässt
den Build mit [`EQ2017`](Diagnostics-de) scheitern. Der Server des SDK begrenzt keine Action, aber die
eigenen Zeitlimits der App (`UseRequestTimeouts`) und ein Reverse Proxy vor der App können die Anfrage früher beenden
(viele beenden sie nach 60 oder 100 Sekunden).
Arbeit ohne Grenze sollte sofort zurückkehren und ihr Ergebnis später über ein
[`ServerTopic<T>`](ServerEvents-de) senden.

## 🔒 Eine Seite, die Autorisierung verlangt

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="WithPageAuthorization" src="src/eQuantic.UI.Server" -->

```csharp
[Page("/backoffice/queue")]
[Authorize(Policy = "Backoffice")]
public sealed class VerificationQueuePage : StatefulComponent, IServerPrefetch { … }
```

Dieselben `[Authorize]` und `[AllowAnonymous]`, die eine Server Action nimmt, bewachen eine Seite.
Ihre Route trägt sie als Endpoint-Metadaten, wie `RequireAuthorization` es täte, also entscheidet die
Autorisierung von ASP.NET Core mit den Schemata und Richtlinien, die die Anwendung konfiguriert hat
(`AddAuthentication`, `AddAuthorization`):

- ein anonymer vollständiger Laden wird vom Standardschema herausgefordert, zum Beispiel durch die
  OpenID-Connect-Umleitung zur Anmeldung;
- eine angemeldete Besucherin ohne die Richtlinie bekommt 403;
- eine Client-Navigation in die Seite bekommt ein 401 oder ein 403 statt der Seite, und der Router
  lädt die Route dann vollständig, sodass die Herausforderung oder das 403 geschieht, wie es bei jedem
  Besuch geschähe;
- eine abgelehnte Anfrage erreicht die Seite nie: Ihr `IServerPrefetch` läuft nicht, und keines ihrer
  Felder wird in das HTML geschrieben.

`[Authorize]` ohne Richtlinie verlangt nur eine angemeldete Besucherin. Unter einer anwendungsweiten
`FallbackPolicy` wird eine mit `[AllowAnonymous]` markierte Seite (die Anmeldeseite) weiter
ausgeliefert, und ebenso die Runtime und die Seitenmodule, die sie braucht. Ein `[Authorize]` auf
Klassenebene bewacht die Seite ebenso wie ihre Server Actions.

Den 404- und 500-Seiten, die eine Anwendung registriert, wird dieselbe Frage gestellt, bevor sie
anstelle einer Route gezeichnet werden, so wie ihre eigenen Routen sie stellen: Eine Seite, die keine
Anforderung nennt, steht unter der `FallbackPolicy`, die Anfrage ist die Ressource der Richtlinie, und
eine Seite, die die Besucherin nicht sehen darf, wird nicht gezeichnet, und ihr `IServerPrefetch`
läuft auch nicht.

## 🛡️ Schutzschichten

### 1. Autorisierung (RBAC)

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxRequestBodySize { get; set; }" src="src/eQuantic.UI.Server" -->

Eine Server Action wird nach derselben Regel autorisiert wie eine Seite: `[Authorize]` und `[AllowAnonymous]` des SDK und die von ASP.NET Core, zu einer Richtlinie zusammengefasst und von der Autorisierung der App selbst entschieden, mit den Schemata und Richtlinien, die die App konfiguriert hat.

- Eine Aktion liest die Attribute ihrer Komponente und dann die ihrer Methode, und das nächstgelegene gewinnt: ein `[AllowAnonymous]` an der Methode öffnet sie, was immer ihre Komponente verlangt, und ein `[Authorize]` an der Methode schließt sie, welches `[AllowAnonymous]` ihre Komponente auch trägt. Zwei `[Authorize]` an einer Methode werden beide verlangt.
- Die `AuthenticationSchemes` der Richtlinie werden authentifiziert: die Aktion einer Seite, die das Schema `Staff` verlangt, läuft nicht für einen Nutzer, den das Standardschema angemeldet hat.
- Eine Aktion, die keine Anforderung nennt, steht unter der `FallbackPolicy` der App, wie ein Endpunkt: eine App, die eine festlegt, schützt jede Aktion, die sie nicht mit `[AllowAnonymous]` öffnet.
- Die Richtlinie wird mit der Anfrage als Ressource ausgewertet, wie die einer Seite.
- Ein nicht angemeldeter Aufrufer erhält `401 Unauthorized`, einer ohne die Richtlinie `403 Forbidden`, und die Aktion läuft nicht. Die Antwort sagt nur „Access denied.“: die Rollen und Richtlinien, die fehlten, bleiben im Log des Servers.

Die Seite, in der eine Komponente gezeichnet wird, kann eine Anfrage nicht beweisen, also wird eine Aktion nicht durch sie autorisiert: eine Komponente, die einer geschützten Seite dient, trägt das `[Authorize]` der Seite selbst, oder die `FallbackPolicy` der App deckt sie ab. `AddUI` registriert die Autorisierungsdienste von ASP.NET Core, die dafür nötig sind, und ändert nichts an dem, was die App registriert hat.

### 2. Payload-Validierung

Um Injektionsangriffe und übermäßigen Ressourcenverbrauch zu verhindern:

- **Nur JSON**: ein Körper mit einem anderen Content-Type wird mit `415` abgelehnt, bevor etwas davon gelesen wird.
- **Größenbegrenzung**: jeder Körper wird durch eine Obergrenze gelesen, 1 MB, sofern die App keine andere nennt, und einer darüber wird mit `413` abgelehnt, auch wenn eine frühere Middleware schon begonnen hat, die Anfrage zu lesen:

```json
{
  "Eq": {
    "ServerActions": {
      "MaxRequestBodySize": 4194304
    }
  }
}
```

- **Typ-Whitelist**: Die Deserialisierung der Argumente ist auf bekannte und sichere Typen beschränkt, was Angriffe durch unsichere Deserialisierung verhindert. Fehlerhafte Argumente sind der Fehler des Aufrufers: sie antworten mit `400` und hinterlassen eine Warnung im Log, keinen Fehler.
- **DataAnnotations**: Die Attribute der Argumente werden validiert, bevor die Action läuft, und eine Verletzung antwortet `400` mit den Pfaden und Meldungen der Felder, ohne zu laufen. Die Form steht in [Server Integration](ServerIntegration-de). Es gibt kein Abschalten: Eine Action, die ein ungültiges Modell annehmen muss, nimmt einen Typ ohne die Attribute.
- **Dateien**: ein `UploadedFile` wird nur als eigener Parameter einer Aktion an den Eintrag des Uploads auf dem Server gebunden. Eines innerhalb eines anderen Werts (eines DTO, einer Liste) wird abgelehnt, denn es wäre das, was der Aufrufer geschrieben hat: nehmen Sie die Datei als eigenen Parameter.
- **Das Ergebnis** wird als der Typ geschrieben, den die Aktion deklariert: eine Entität, die zurückgegeben wird, wo eine Zusammenfassung deklariert ist, sendet die Felder der Zusammenfassung.

### 3. Registrierung der Aktionen

Nur Methoden, die ausdrücklich mit `[ServerAction]` markiert sind, können aufgerufen werden. Es ist nicht möglich, eine beliebige öffentliche Methode über die API aufzurufen, womit die Angriffsfläche beherrscht bleibt.

Die ID einer Aktion ist der vollständige Name ihrer Komponente und der Name der Aktion (`MyApp.Pages.Orders/Export`), vom Compiler geschrieben und vom Server aus derselben Deklaration registriert, sodass zwei Komponenten gleichen Namens nie eine ID teilen. Zwei Methoden unter einer ID (zwei Überladungen oder zwei gleiche `Name`) halten die App beim Start an und nennen beide. Die ID eines Aufrufers kommt in einer Zeile ins Log, und eine unbekannte antwortet „Action not found.“, ohne wiederholt zu werden.

### 4. Woher die Anfrage kam

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

Eine Server Action lehnt eine Anfrage ab, die die Seite einer anderen Website sendet, bevor etwas davon gelesen wird. Der Browser sagt, woher eine Anfrage kam, und der Endpoint antwortet `403 Forbidden`, wenn:

- die `Origin` weder der eigene Host der Anwendung noch eine von der Anwendung erlaubte Origin ist, das opake `Origin: null` eingeschlossen;
- es keine `Origin` gibt und `Sec-Fetch-Site` `cross-site` oder `same-site` sagt.

Eine Anfrage ohne beide Header ist nicht die eines Browsers und läuft. Der eigene Host der Anwendung ist der `Host` der Anfrage: Hinter einem Proxy, der ihn umschreibt, stellt `app.UseForwardedHeaders()` ihn aus den Proxies wieder her, denen die Anwendung vertraut, und ein rohes `X-Forwarded-Host` wird nie gelesen. Host und Port werden verglichen, nicht das Schema, und ein `Host` ohne Port steht für den Standardport der Origin, eine Anwendung hinter einem Proxy, der TLS beendet, braucht also keine Einstellung.

Eine Seite, die von einer anderen Domain als ihre Aktionen ausgeliefert wird, führt diese Origin auf, in der `appsettings.json`:

```json
{
  "Eq": {
    "ServerActions": {
      "AllowedOrigins": [ "https://admin.example.com" ]
    }
  }
}
```

oder in der `Program.cs`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

Jede Origin ist `scheme://host[:port]`, ohne Pfad und ohne Query. Eine, die das nicht ist, hält die Anwendung beim Start an und nennt den Wert.

### 5. Das Dokument der Seite

Das Dokument, das der Server für eine Seite sendet, trägt, was die Cookies des Besuchers gewählt haben (Theme, Dichte, Kultur), und, wenn die Seite auf dem Server gerendert wird, den Zustand der Seite selbst. Drei Regeln gelten dafür, und die App schreibt für keine davon etwas:

- **Jeder Wert wird einmal geschrieben.** Das auf dem Server gerenderte Markup, der Zustand und die Konfiguration des Clients füllen die Vorlage des Dokuments in einem Durchgang, sodass Text, den ein Besucher eingegeben hat, so geschrieben wird, wie er kam, auch wenn er wie einer der Platzhalter der Vorlage aussieht.
- **Es wird nie gespeichert.** Jede Antwort der Route einer Seite, das Dokument und der Zustand, den eine Navigation anfragt, wird mit `Cache-Control: no-store` gesendet, sodass kein Browser-Cache, Proxy oder CDN die Seite eines Besuchers für den nächsten aufbewahrt.
- **Es geht nur komprimiert hinaus, wenn nichts darin dem Besucher gehört** (*seit 0.3.0-preview.2*). Eine komprimierte Antwort, die ein Geheimnis neben einem Text enthält, den eine andere Website gewählt hat, verrät das Geheimnis über ihre Länge (BREACH). Das Dokument einer Seite und das JSON einer Action werden nur für eine Anfrage komprimiert, die nichts von dem trägt, was ein Browser von sich aus anhängt (ein Cookie, das das SDK nicht kennt, einen `Authorization`-Header, ein Client-Zertifikat, einen angemeldeten Benutzer), also eine Anfrage, die jeder senden und deren Antwort jeder lesen könnte. [ConfigureCompression](ServerIntegration-de#configurecompression) nennt die Cookies, die das SDK kennt, und wie eine App ihre eigenen deklariert.

### 6. Was die Seite ausführen darf

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="UseContentSecurityPolicy" src="src/eQuantic.UI.Server" -->

Eine Content-Security-Policy sagt dem Browser, welche Skripte, Styles und Verbindungen eine Seite nutzen darf, sodass ein Skript, das jemand in die Seite geschmuggelt hat, nicht läuft. Eine Zeile in `Program.cs` schaltet eine strikte ein:

```csharp
builder.Services.AddUI(options => options.UseContentSecurityPolicy());
```

Die App schreibt keine Policy, keinen Nonce und keinen Skript-Host. Das SDK leitet sie ab:

- **Ein Nonce pro Anfrage.** Jedes Skript und jeder Style, den die Shell schreibt, trägt ihn, ebenso jeder Style, den die Runtime erzeugt, und `'strict-dynamic'` lässt zu, was diese Skripte laden. Ein `style`-Attribut wird für sich zugelassen, da es kein Skript ausführen kann. Eine App ohne die Richtlinie bekommt keine Nonce, da niemand sie lesen würde.
- **Was die Integrationen brauchen.** `UseGtm` deklariert Googles Hosts selbst.
- **Was eine Entwicklungsschleife braucht.** Unter `dotnet watch`, dessen eigenes Skript kein Nonce zulässt, meldet die Policy nur und verweigert nichts, und das Startprotokoll nennt sie.
- **Was der Browser ohnehin verweigern würde.** Ein Inline-Handler, über die Escape-Hatch geschrieben (`OnClientClick`, `OnLoad` oder ein `on…`-Schlüssel von `CustomAttributes`), lässt den Build mit [EQ2115](Diagnostics-de) fehlschlagen, in der App und in jedem Projekt, das sie referenziert.

Die App gibt nur an, was ihr eigener Code braucht, etwa einen anderen Ursprung, den ihr Code aufruft, oder eine Website, die ihre Seiten einrahmen darf, und was je Umgebung variiert, etwa zuerst den reinen Berichtsmodus auf einer Live-App: [UseContentSecurityPolicy](ServerIntegration-de#usecontentsecuritypolicy) hat beides.

Die End-to-End-Suite des Repositorys (`tests/e2e/tests/content-security.spec.ts`) lädt jede Seite des Dashboard-Samples unter der erzwungenen Policy in Chromium, per Adresse und per Navigation, und schlägt bei der ersten Verletzung fehl, wobei sie die Direktive und das Verweigerte nennt.

## 📡 Kommunikationsprotokoll

Die Kommunikation läuft per HTTP POST an den reservierten Endpoint `/api/_equantic/actions`.

- **Payload**: enthält die eindeutige Id der Action und die Liste der serialisierten Argumente.
- **Antwort**: gibt das Ergebnisobjekt oder einen strukturierten Fehler zurück.
