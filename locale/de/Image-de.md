# Image

> 🌐 Diese Seite auf: [English](Image) · [Português](Image-pt-BR) · [Español](Image-es) · [Français](Image-fr) · **Deutsch**

Eine Bitmap in einem **ausdrücklich dimensionierten Platz**. Die Größe ist ein Konstruktorargument
und kein Hinweis, denn das Layout kann die Ausdehnung einer Quelle, die es nicht dekodiert hat, nie
erschließen, und ein Platz, der auf das Netz wartet, ist eine Seite, die sich vor den Augen der
Leserin umbaut.

```csharp
Image("/images/hero.jpg", 640, 360, label: "The team at the 2026 offsite")
```

Mit der Factory geschrieben, wie der Rest des Vokabulars. Derselbe Aufruf realisiert sich im Web und
auf Photon; nichts darin nennt ein Ziel.

## Der Platz

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `source` | `string` | Wo die Grafik liegt. Ein Pfad, den das Ziel holen kann. |
| `width` | `float` | Die Breite des Platzes, in dichteunabhängigen Pixeln. |
| `height` | `float` | Die Höhe des Platzes. |
| `fit` | `ImageFit` | Wie die Grafik den Platz füllt. `Cover` als Voreinstellung. |
| `label` | `string` | Was ein Screenreader sagt. **Leer heißt dekorativ**, und das ist die HTML-Regel und gilt auf beiden Zielen. |
| `darkSource` | `string?` | Die Grafik für den DUNKLEN Modus, wenn ein Bild nicht beide bedienen kann. |
| `cornerRadius` | `CornerRadii` | Der Radius je Ecke; die Grafik wird darauf beschnitten. |
| `focalPoint` | `Point?` | Der Punkt des Bildes, den der Platz hält; die Mitte, wenn er fehlt. |
| `zoom` | `float` | Wie viel näher als sein Fit das Bild gezeichnet wird; 1, das Fit, als Voreinstellung. |

```csharp
Image("/brand/wordmark.svg", 180, 40,
    label: "",            // dekorativ: der Name daneben sagt es schon
    darkSource: "/brand/wordmark-white.svg",
    cornerRadius: new CornerRadii(8))
```

## Vom Layout bemessen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public sealed record ImageSource" src="src/eQuantic.UI.Primitives" -->

`width` und `height` sind je ein `SizeValue`: eine Zahl in dp, `SizeValue.Fill`, das Fenster abzüglich eines
Einzugs (`SizeValue.WindowMinus`) oder weggelassen. `source` ist eine `ImageSource`: wo das Bild liegt und,
wenn bekannt, die Größe, die seine Datei angibt. Ein `string` wird weiterhin in eine ohne Größe umgewandelt,
also gelten ab diesem Release für die Zeilen `source`, `width` und `height` der Tabelle oben diese Typen.

```csharp
Image(Images.Hero, SizeValue.Fill, aspectRatio: 4f / 5)   // die Breite der Spalte in 4:5, die Fotografie füllt sie
Image(Images.BrandLogo, height: 28, label: "Acme")        // die Breite folgt aus dem Seitenverhältnis der Datei
Image(photoUrl, SizeValue.Fill, aspectRatio: 4f / 3)      // eine Adresse, die erst zur Laufzeit bekannt ist
```

Die Box folgt aus den beiden Größen und einem Seitenverhältnis, Breite durch Höhe, und nie aus der dekodierten
Datei. Das Verhältnis ist `aspectRatio`, wenn du es angibst, sonst das der Quelle.

| Was du angibst | Die Box |
| --- | --- |
| Beide Größen | Genau diese. `fit`, `focalPoint` und `zoom` zeichnen das Bild darin. |
| Eine Größe | Die andere ist diese Größe geteilt durch oder mal das Verhältnis. |
| Keine | Die eigene Größe der Quelle, in dp. |

Ein `Fill` auf einer Achse, die das Elternelement nicht begrenzt, wird wie eine weggelassene Achse abgeleitet
und ist 0, wo kein Verhältnis bekannt ist. `image.HeightAt(width)` und `image.WidthAt(height)` liefern die
andere Seite, und `imageSource` von `Avatar` nimmt ebenfalls eine `ImageSource`.

Ein `string` gibt keine Größe an. Gib also beide Größen an, oder eine und ein `aspectRatio`, oder eine Quelle,
die ihre Größe kennt: ein Mitglied von [`Images`](#der-katalog-images) oder
`new ImageSource(location, width, height)`. Eine Box, die ein Verhältnis oder eine Größe braucht, die niemand
angibt, wird beim Bauen des Bildes mit einer `ArgumentException` abgelehnt, die die Quelle nennt, auf dem
Server wie im Browser. Ist die Quelle eine `string`-Konstante, sagt es schon der Build
([`EQ3109`](Diagnostics-de)).

Die Box steht im Layout, bevor die Datei ankommt, also bewegt sich die Seite dann nicht. Ein Fall bewegt sich
noch: eine füllende Breite in einem Elternelement, das seine Breite aus dem Inhalt nimmt, etwa eine
inhaltsbreite Zeile in einer inhaltsbreiten Spalte. Im Browser steht sie bei 0, bis die Datei ankommt.

Jedes Bild ist ein Block. Eines mit fester Größe behält sie in einer überlaufenden Zeile oder Spalte, und ein
füllendes gibt Platz zurück. Ein `darkSource` wird in der Box der hellen Grafik gezeichnet: Wird eine Seite aus
den Dateien abgeleitet und weichen die beiden Formen ab, wird das Bild abgelehnt. `aspectRatio` oder beide
Größen anzugeben, klärt das.

## Der Katalog Images

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public static class ImageCatalog" src="src/eQuantic.UI.Native.Build" -->

Der Build einer Web-App (`eQuantic.UI.Sdk`) liest den Header jeder PNG-, JPEG-, GIF-, WebP-, AVIF- und
SVG-Datei unter `wwwroot` und schreibt eine Klasse `Images` mit einer `ImageSource` je Datei: die Adresse,
unter der sie ausgeliefert wird, und die Größe, die sie angibt, so gedreht, wie ein Browser sie zeigt. Ein
Bildschirm nennt ein Mitglied und schreibt kein `using`:

```csharp
Image(Images.Hero, SizeValue.Fill)   // wwwroot/images/hero.jpg
```

Ein Mitglied heißt nach dem Pfad der Datei unter `wwwroot`, ohne Endung, und ein erster Ordner namens `images`
entfällt: `images/hero.jpg` ist `Images.Hero`, `brand/logo-dark.svg` ist `Images.BrandLogoDark`. Von zwei
Dateien, die denselben Namen bekämen, erhält die zweite kein Mitglied.

Eine Datei, die ohne Mitglied bleibt, weil ihre Größe nicht lesbar oder ihr Name nicht verwendbar ist, erhält eine
Warnung mit dem Grund ([`EQ4016`](Diagnostics-de)), ein symbolischer Link weder das eine noch das andere.
Ebenso wenig ein Bild, das das Projekt aus seinem Inhalt nimmt (`<Content Remove="wwwroot/drafts/**" />`), denn die veröffentlichte App hat es nicht. Ein gelöschtes Bild nimmt sein Mitglied mit, sodass ein Bildschirm, der es noch
nennt, nicht mehr kompiliert. Der Katalog liegt im Wurzel-Namespace der App, und `EqImagesNamespace`
verschiebt ihn. Das Photon-SDK schreibt keinen Katalog: Eine native App gibt die Größe mit
`new ImageSource(location, width, height)` an.

Eine Seite, die ein Mitglied nennt, nimmt die ganze Klasse in den Browser mit, dort ist also die Adresse jedes
Bildes unter `wwwroot` lesbar. Ein Bild, das noch niemand finden soll, gehört nicht in diesen Ordner.

## Fit

| `ImageFit` | Was es tut |
| --- | --- |
| `Cover` | Füllen mit zentriertem Beschnitt. Die Voreinstellung, und was eine Fotografie will. |
| `Contain` | Mit Balken im Platz, die ganze Quelle sichtbar. |
| `Stretch` | Verzerrendes Füllen. Für Grafik reserviert, die das verträgt. |

## Ausschnitt: ein Fokuspunkt und ein Zoom

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="Point FocalPoint" src="src/eQuantic.UI.Primitives" -->

```csharp
Image("/photos/ana.jpg", 220, 220, ImageFit.Cover, "Ana at the counter",
    cornerRadius: new CornerRadii(110),
    focalPoint: new Point(0.3f, 0.7f),
    zoom: 1.5f)
```

Eine Fotografie, die in einen Kreis zugeschnitten wird, behält ihr Motiv nur, wenn etwas sagt, wo es
ist. `FocalPoint` ist dieser Punkt, als Bruchteile des Bildes von seiner linken oberen Ecke aus (0
bis 1 auf jeder Achse): Der Punkt des Bildes an diesem Bruchteil steht am selben Bruchteil des
Platzes, also behält `(0.3, 0.7)` ein Gesicht, das im Bild unten und links sitzt, was auch immer das
Fit abschneidet. Die Mitte, der Standard, ist der Zuschnitt, den das Fit von selbst macht. `Zoom`
zeichnet das Bild näher als sein Fit, um denselben Punkt: 1, der Standard, ist das Fit, und 1.5
zeichnet es eineinhalbmal so groß. Der Fokuspunkt behält seinen Ort, also füllt ein gezoomtes Bild
seinen Platz weiterhin und zeigt nie etwas über seinen eigenen Rand hinaus. Ein Fokuspunkt außerhalb
von 0 bis 1 oder ein Zoom unter 1 wirft eine Ausnahme, wenn das Bild gebaut wird, und nennt
`focalPoint` oder `zoom`.

Im Web ist der Fokuspunkt `object-position`, und ein Zoom ist ein `scale` um einen
`transform-origin` am selben Punkt, in einem Rahmen von der Größe des Platzes, der das Bild
beschneidet und den Radius trägt. Der Server schreibt all das, also ändert die Hydration nichts, und
ein Bild, das keines von beiden setzt, schreibt nichts davon. Photon platziert und zoomt
das Bild nach denselben zwei Regeln. *Wie löst Flutter das?* `Image.alignment` mit einem
`FractionalOffset` und ein `Transform.scale` darum.

## Die dunkle Grafik ist ein PAAR, keine Verzweigung

Eine Wortmarke, in Tinte für helle Flächen und in Weiß für dunkle gezeichnet, kann nicht eine Datei
sein. Farben lösen das mit einem [`ColorToken`](DesignSystem-de)-Paar; Grafiken können das nicht,
also lebt das Paar am Knoten, und der Realisierer löst es auf dieselbe Weise auf: **keine
Verzweigung im Anwendungscode, und keine Modusfrage zur Malzeit**.

Im Web gehen beide Quellen mit, und CSS zeigt eine, der Vorliebe des Betriebssystems *und* dem
erzwungenen Modus der Anwendung selbst folgend, den der Theme-Controller als `data-theme`
einstempelt. Photon zeichnet die Grafik des Modus des Fensters, und ein bei offenem Fenster umgeschalteter Modus zeichnet die andere; jede Grafik wird nur einmal dekodiert (*Seit 0.2.0-preview.75*).

## Was jedes Ziel zeichnet

**Web**: ein `<img>` mit der Breite und Höhe des Platzes, dem `object-fit` aus `Fit`, dem
`border-radius` aus `CornerRadius`, dem `src` aus `Source` und dem `alt` aus `Label`.

**Photon**: Der Decoder der Plattform selbst liest die Quelle (ImageIO und CoreGraphics auf Apple, WIC unter Windows), und die Engine zeichnet sie mit demselben Fit, demselben Radius, demselben Fokuspunkt und demselben Zoom. Eine Quelle, die er nicht lesen kann, zeichnet unter demselben Radius eine `SurfaceSubtle`-Platzhalterbox, damit die Form der Seite auf beiden Zielen dieselbe ist, auch während die Pixel es nicht sind. Ein Bild, dessen Pixel in ein Array nicht passen, mehr als 2 GiB RGBA (etwa 23.170 mal 23.170 Pixel), wird vor jeder Zuweisung abgelehnt, mit einer `NotSupportedException`, die seine Größe nennt, statt halb dekodiert zu werden (*Seit 0.2.0-preview.75*).

Zäune der v1, von beiden geteilt: Nine-Slice, die Lade- und Fehlerzustände und das Überblenden beim
Dekodieren kommen mit den Asset- und Animationssystemen, statt an diesem Knoten anzukommen.

---

# Serverseitige Bildoptimierung

`eQuantic.UI.Images` fügt einen **Endpoint** hinzu: einen eigenständigen Dienst, der Bilder auf
Verlangen skaliert, neu kodiert und zwischenspeichert.

**Lesen Sie das zuerst, denn die Form dieser Funktion ist nicht, wonach sie aussieht.** Der Endpoint
ist nicht an den `Image`-Knoten verdrahtet. Nichts im Vokabular verlangt von ihm eine skalierte
Variante, und der Knoten hat keine Eigenschaft für Qualität, srcset oder Opt-in. Ausgeliefert wird
der Dienst; etwas darauf zu richten ist heute der Zug des Aufrufers.

## Ihn einschalten

```csharp
builder.Services.AddUI(options =>
{
    options.UseImageOptimization(opts =>
    {
        opts.DefaultQuality = 90;              // eine der Qualities, Standard 75
        opts.Formats = ["image/webp"];         // bevorzugte Ausgabeformate
        opts.CacheTtlSeconds = 14400;          // Standard 4 Stunden
        opts.MaxSourceSize = 10 * 1024 * 1024; // Standard 10 MB
    });
});

app.UseStaticFiles();
app.MapUI();   // mappt /_equantic/image
```

## Der Kontrakt

```text
GET /_equantic/image?url=<path>&w=<width>&q=<quality>
```

| Parameter | Regel |
| --- | --- |
| `url` | Pflicht. Muss mit `/` beginnen und darf kein `..` enthalten, kann also den Content-Root nicht verlassen. |
| `w` | Pflicht. Muss eine der `DeviceSizes` oder `ImageSizes` sein, sonst ist die Antwort **400** und nennt die erlaubten Werte. |
| `q` | Optional, 1 bis 100, auf die nächste der `Qualities` gerundet (*Seit 0.2.0-preview.68*). Fällt auf `DefaultQuality` zurück. |

Das Format der Antwort wird aus dem `Accept`-Header der Anfrage gegen `Formats` verhandelt, mit einem
Rückfall, den der Browser immer lesen kann. Ein Cache-Fehlschlag skaliert, konvertiert und schreibt
das Ergebnis in `CacheDirectory`; ein Treffer liefert die zwischengespeicherten Bytes mit
`Cache-Control: public, max-age=<CacheTtlSeconds>`. Eine Quelle größer als `MaxSourceSize` wird
abgelehnt statt dekodiert, wer sie auch übergibt: Der Optimierer und der Platzhaltergenerator hören am
Budget auf zu lesen, also wird ein Strom, den ein Aufrufer öffnet, daran gehalten wie eine Datei unter
`wwwroot`.

### Was er liest, und was zurückkommt

Eine Quelle wird gelesen, wenn ihre Bytes ein JPEG, PNG, GIF, WebP oder BMP sind, was ihr Name auch
sagt. Ein `.tiff` wird abgelehnt, bevor es geöffnet wird, und eine Datei, die der Optimierer nicht
lesen kann, oder eine, deren Header mehr als 16.383 × 16.383 Pixel verlangt, bekommt **400**
geantwortet, ohne dass ein Pixel dekodiert wurde. Der Optimierer läuft auf SkiaSharp, und seine
Natives für Linux, macOS und Windows kommen mit dem Paket, es gibt also nichts zu installieren und
keinen Lizenzschlüssel zu setzen.

- **Orientierung.** Die Orientierung, die eine Kamera aufgezeichnet hat, wird auf die Pixel
  angewandt, `w` ist also die Breite wie angezeigt, und `ImageOptimizer.GetDimensionsAsync` antwortet
  die Größe wie angezeigt.
- **Animation.** Ein animiertes GIF oder WebP wird ausgeliefert, wie es ist, mit seinem eigenen
  Content-Type, so wie der Optimierer von Next.js eines ausliefert: Kein Encoder hier schreibt
  Einzelbilder.
- **Die Antwort.** Sie ist eines der Formate, die ein Encoder hier schreibt, also nimmt `Formats`
  `image/webp`, `image/png` und `image/jpeg`, und jedes andere, `image/avif` eingeschlossen, hält die
  Anwendung beim Start an. Die Pixel sind sRGB und tragen kein Farbprofil, was ein Browser als sRGB
  liest.

## Optionen

| Option | Standard | Bedeutung |
| --- | --- | --- |
| `DefaultQuality` | `75` | Die Qualität, wenn die Anfrage sie nicht nennt. |
| `Qualities` | `50, 75, 90, 100` | Die Qualitäten, in denen er kodiert; das `q` einer Anfrage wird auf die nächste gerundet, sodass eine Datei keine Kopie je `q` ist (*Seit 0.2.0-preview.68*). `DefaultQuality` ist eine davon. |
| `DeviceSizes` | `640, 750, 828, 1080, 1200, 1920, 2048, 3840` | Breiten für Bilder in voller Breite. |
| `ImageSizes` | `32, 48, 64, 96, 128, 256, 384` | Breiten für Bilder kleiner als der Viewport. |
| `Formats` | `image/webp` | Ausgabeformate, das beste zuerst: `image/webp`, `image/png`, `image/jpeg`. |
| `CacheTtlSeconds` | `14400` | Was die Antwort dem Browser sagt. |
| `CacheDirectory` | `<temp>/equantic-images-<user>/<app>` (*Seit 0.3.0-preview.3*) | Wo die kodierten Ergebnisse liegen. |
| `MaxCacheSize` | `512 MiB` | Das Meiste, was der Cache auf der Festplatte hält; darüber gehen die ältesten Kopien (*Seit 0.2.0-preview.68*). Es gibt eine Kopie je Datei, wie auch immer die URL geschrieben ist. |
| `MaxSourceSize` | `10 MB` | Darüber wird eine Quelle abgelehnt, vom Endpoint gelesen oder von einem Aufrufer übergeben. |

### Einstellungen je Umgebung

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

Jede Option wird auch aus der Konfiguration gelesen, und was `UseImageOptimization` sagt, gilt vor ihr:

```json
"Eq": {
  "Images": {
    "Qualities": [ 60, 80 ],
    "DefaultQuality": 80,
    "CacheDirectory": "/var/cache/acme/images"
  }
}
```

Eine Liste, die der Abschnitt nennt, tritt an die Stelle der vorgegebenen. Ein relatives `CacheDirectory` liegt unter dem
Inhaltsstamm der App, und ohne eines gehen die Kopien in einen eigenen Ordner der App unter dem temporären Ordner des
Systems, den kein anderer Benutzer der Maschine öffnen kann, also braucht eine veröffentlichte App keine Einstellung, um sie
zu behalten. Der Server schreibt den Ordner, den er nutzt, in sein Log, und ein Ordner, in den er nicht schreiben darf, kostet
nur die Kopien: Jedes Bild wird dann für die Anfrage optimiert, die es verlangt. Ein Wert, den der Optimierer nicht annehmen kann, hält die App beim Start an, mit einem Fehler, der seinen
Schlüssel nennt.

## Unscharfe Platzhalter

`BlurPlaceholderGenerator` macht aus einem Strom oder einer Datei eine winzige
base64-Data-URL. Aus den Diensten aufgelöst, die `UseImageOptimization` registriert, oder injiziert,
liest er keine Quelle über das `MaxSourceSize` der Anwendung hinaus:

```csharp
var placeholders = app.Services.GetRequiredService<BlurPlaceholderGenerator>();
var placeholder = await placeholders.GenerateFromFileAsync("wwwroot/images/hero.jpg");
```

Er ist aus demselben Grund ein eigenständiger Helfer, aus dem der Endpoint es ist: Das Vokabular hat
keine Platzhaltereigenschaft, der man das Ergebnis geben könnte.

## Siehe auch

- [Komponenten](Components-de): der Rest des Vokabulars
- [Design System](DesignSystem-de): die Tokens, darunter das `ColorToken`-Paar, das `DarkSource` spiegelt
- [Styling](Styling-de): das `HtmlElement` und die Notluke nur fürs Web
