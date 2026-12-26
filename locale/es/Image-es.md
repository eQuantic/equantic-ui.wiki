# Image

> 🌐 Esta página en: [English](Image) · [Português](Image-pt-BR) · **Español** · [Français](Image-fr) · [Deutsch](Image-de)

Un bitmap en un **slot de tamaño explícito**. El tamaño es un argumento del constructor y no una
pista, porque el layout nunca puede inferir la extensión de una fuente que no ha decodificado, y un
slot que espera a la red es una página que se reacomoda delante de quien lee.

```csharp
Image("/images/hero.jpg", 640, 360, label: "The team at the 2026 offsite")
```

Escrito con la factory, como el resto del vocabulario. La misma llamada se realiza en la web y en
Photon; nada en ella nombra un destino.

## El slot

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `source` | `string` | Dónde está la ilustración. Una ruta que el destino pueda descargar. |
| `width` | `float` | El ancho del slot, en píxeles independientes de la densidad. |
| `height` | `float` | El alto del slot. |
| `fit` | `ImageFit` | Cómo la ilustración llena el slot. `Cover` por defecto. |
| `label` | `string` | Lo que dice un lector de pantalla. **Vacío significa decorativo**, que es la regla de HTML y se sostiene en los dos destinos. |
| `darkSource` | `string?` | La ilustración para el modo OSCURO, cuando una sola imagen no puede servir a los dos. |
| `cornerRadius` | `CornerRadii` | El radio por esquina; la ilustración se recorta a él. |
| `focalPoint` | `Point?` | El punto de la imagen que sostiene el slot; el centro si se omite. |
| `zoom` | `float` | Cuánto más cerca que su fit se dibuja la imagen; 1, el fit, por defecto. |

```csharp
Image("/brand/wordmark.svg", 180, 40,
    label: "",            // decorativo: el nombre que está al lado ya lo dice
    darkSource: "/brand/wordmark-white.svg",
    cornerRadius: new CornerRadii(8))
```

## Dimensionada por el layout

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public sealed record ImageSource" src="src/eQuantic.UI.Primitives" -->

`width` y `height` son cada uno un `SizeValue`: un número de dp, `SizeValue.Fill`, la ventana menos un margen
(`SizeValue.WindowMinus`), u omitido. `source` es un `ImageSource`, que guarda dónde está la imagen y, cuando se
conoce, el tamaño que declara su archivo. Una `string` sigue convirtiéndose en uno que no declara tamaño, así
que en esta release las filas `source`, `width` y `height` de la tabla de arriba se leen con estos tipos.

```csharp
Image(Images.Hero, SizeValue.Fill, aspectRatio: 4f / 5)   // el ancho de la columna en 4:5, con la fotografía cubriéndolo
Image(Images.BrandLogo, height: 28, label: "Acme")        // el ancho sale del aspecto del propio archivo
Image(photoUrl, SizeValue.Fill, aspectRatio: 4f / 3)      // una dirección que solo se conoce al ejecutar
```

La caja sale de los dos tamaños y de un aspecto, el ancho dividido por el alto, y nunca del archivo
decodificado. El aspecto es el `aspectRatio` cuando lo declaras, y el de la propia fuente en los demás casos.

| Lo que das | La caja |
| --- | --- |
| Los dos tamaños | Esos. `fit`, `focalPoint` y `zoom` dibujan la imagen dentro. |
| Un tamaño | El otro es ese tamaño dividido, o multiplicado, por el aspecto. |
| Ninguno | El tamaño de la propia fuente, en dp. |

Un `Fill` en un eje que el padre no limita se deriva como un eje omitido, y vale 0 cuando no hay aspecto.
`image.HeightAt(width)` e `image.WidthAt(height)` responden el otro lado, y el `imageSource` de `Avatar` también
recibe un `ImageSource`.

Una `string` no declara tamaño, así que da los dos tamaños, o uno y un `aspectRatio`, o usa una fuente que
declare el suyo: un miembro de [`Images`](#el-catálogo-images), o `new ImageSource(location, width, height)`.
Una caja que necesita un aspecto o un tamaño que nadie declara se rechaza donde se construye la imagen, con
una `ArgumentException` que nombra la fuente, en el servidor y en el navegador. Cuando la fuente es una
constante string, la compilación lo dice antes ([`EQ3109`](Diagnostics-es)).

La caja se coloca antes de que llegue el archivo, así que la página no se mueve cuando llega. Un caso todavía
se mueve: un ancho que llena dentro de un padre que toma su ancho del contenido, como una fila ajustada al
contenido dentro de una columna ajustada al contenido. En el navegador queda en 0 hasta que llega el archivo.

Toda imagen es un bloque. Una de tamaño fijo lo conserva en una fila o columna que desborda, y una que llena
devuelve espacio. Un `darkSource` se dibuja en la caja del arte claro: cuando un lado se deriva de los archivos
y las dos formas difieren, la imagen se rechaza, y declarar `aspectRatio` o los dos tamaños lo resuelve.

## El catálogo Images

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static class ImageCatalog" src="src/eQuantic.UI.Native.Build" -->

La compilación de una app web (`eQuantic.UI.Sdk`) lee la cabecera de todo PNG, JPEG, GIF, WebP, AVIF y SVG
bajo `wwwroot` y escribe una clase, `Images`, con un `ImageSource` por archivo: la dirección en la que se sirve
y el tamaño que declara, girado como lo muestra un navegador. Una pantalla nombra un miembro y no escribe
ningún `using`:

```csharp
Image(Images.Hero, SizeValue.Fill)   // wwwroot/images/hero.jpg
```

Un miembro toma el nombre de la ruta del archivo bajo `wwwroot`, sin la extensión, y una primera carpeta
llamada `images` se omite: `images/hero.jpg` es `Images.Hero`, `brand/logo-dark.svg` es `Images.BrandLogoDark`.
De dos archivos que tomarían el mismo nombre, el segundo no recibe miembro.

Un archivo que se queda sin miembro, porque su tamaño no se puede leer o su nombre no se puede usar, produce una
advertencia que dice el motivo ([`EQ4016`](Diagnostics-es)), y un enlace simbólico no recibe ni lo uno ni lo otro.
Tampoco una imagen que el proyecto saca de su contenido (`<Content Remove="wwwroot/drafts/**" />`), que la app publicada no tiene. Una imagen borrada se lleva su miembro, así que una pantalla que aún la nombra
deja de compilar. El catálogo está en el namespace raíz de la app, y `EqImagesNamespace` lo
mueve. El SDK de Photon no escribe catálogo: una app nativa declara el tamaño con
`new ImageSource(location, width, height)`.

Una página que nombra un miembro lleva la clase entera al navegador, así que la dirección de cada imagen bajo
`wwwroot` se puede leer allí. Una imagen que nadie debe encontrar todavía no tiene lugar en esa carpeta.

## Fit

| `ImageFit` | Qué hace |
| --- | --- |
| `Cover` | Llenado con recorte centrado. El valor por defecto, y lo que quiere una fotografía. |
| `Contain` | Con bandas dentro del slot, la fuente entera visible. |
| `Stretch` | Llenado con distorsión. Reservado para arte que lo tolera. |

## Encuadre: un punto focal y un zoom

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="Point FocalPoint" src="src/eQuantic.UI.Primitives" -->

```csharp
Image("/photos/ana.jpg", 220, 220, ImageFit.Cover, "Ana at the counter",
    cornerRadius: new CornerRadii(110),
    focalPoint: new Point(0.3f, 0.7f),
    zoom: 1.5f)
```

Una fotografía recortada en un círculo solo conserva a su sujeto si algo dice dónde está.
`FocalPoint` es ese punto, como fracciones de la imagen desde su esquina superior izquierda (0 a 1
en cada eje): el punto de la imagen en esa fracción queda en la misma fracción del slot, así que
`(0.3, 0.7)` conserva un rostro que está abajo y a la izquierda en el encuadre, sea lo que sea lo
que recorte el fit. El centro, el valor por defecto, es el recorte que el fit hace por sí solo.
`Zoom` dibuja la imagen más cerca de lo que la deja el fit, alrededor del mismo punto: 1, el valor
por defecto, es el fit, y 1.5 la dibuja una vez y media más grande. El punto focal conserva su
lugar, así que una imagen con zoom sigue llenando su slot y nunca se ve más allá de su propio borde.
Un punto focal fuera de 0 a 1, o un zoom por debajo de 1, lanza una excepción cuando se construye la imagen,
nombrando `focalPoint` o `zoom`.

En la web el punto focal es `object-position`, y un zoom es un `scale` alrededor de un
`transform-origin` en el mismo punto, dentro de un marco del tamaño del slot que recorta la imagen y
lleva el radio. El servidor escribe todo eso, así que la hidratación no cambia nada, y una imagen
que no fija ninguno de los dos no escribe nada de eso. Photon coloca y amplía la imagen con
las mismas dos reglas. *¿Cómo lo resuelve Flutter?* `Image.alignment` con un `FractionalOffset`, y
un `Transform.scale` alrededor de él.

## La ilustración oscura es un PAR, no un desvío

Un wordmark dibujado en tinta para superficies claras y en blanco para las oscuras no puede ser un
solo archivo. Los colores resuelven esto con un par de [`ColorToken`](DesignSystem-es); las
ilustraciones no pueden, así que el par vive en el nodo y el realizador lo resuelve del mismo modo:
**sin desvío en el código de la aplicación, y sin ninguna pregunta de modo en el momento de pintar**.

En la web viajan las dos fuentes y el CSS muestra una, siguiendo la preferencia del sistema operativo
*y* el modo forzado por la propia aplicación, que el controlador de tema estampa como `data-theme`. Photon dibuja el arte del modo de la ventana, y un modo cambiado con la ventana abierta dibuja el otro; cada arte se decodifica una sola vez (*Desde 0.2.0-preview.75*).

## Lo que dibuja cada destino

**Web**: un `<img>` con el ancho y el alto del slot, el `object-fit` que viene de `Fit`, el
`border-radius` que viene de `CornerRadius`, el `src` de `Source` y el `alt` de `Label`.

**Photon**: el decodificador de la propia plataforma lee la fuente (ImageIO y CoreGraphics en Apple, WIC en Windows), y el motor la dibuja con el mismo fit, el mismo radio, el mismo punto focal y el mismo zoom. Una fuente que no puede leer dibuja una caja de placeholder `SurfaceSubtle` bajo el mismo radio, para que la forma de la página sea la misma en los dos destinos incluso mientras los píxeles no lo son. Una imagen cuyos píxeles no caben en un array, más de 2 GiB de RGBA (unos 23.170 por 23.170 píxeles), se rechaza antes de asignar nada, con una `NotSupportedException` que nombra su tamaño, en lugar de decodificarse a medias (*Desde 0.2.0-preview.75*).

Vallas de la v1, compartidas por los dos: el nine-slice, los estados de carga y de error, y el
crossfade de decodificación se suman junto con los sistemas de assets y de animación, en lugar de
llegar a este nodo.

---

# Optimización de imágenes en el servidor

`eQuantic.UI.Images` añade un **endpoint**: un servicio independiente que redimensiona, recodifica y
cachea imágenes a demanda.

**Lee esto primero, porque la forma de la funcionalidad no es lo que parece.** El endpoint no está
conectado al nodo `Image`. Nada del vocabulario le pide una variante redimensionada, y el nodo no
tiene propiedad de calidad, de srcset ni de opt-in. Lo que se entrega es el servicio; apuntar algo
hacia él es hoy la jugada de quien llama.

## Habilitarlo

```csharp
builder.Services.AddUI(options =>
{
    options.UseImageOptimization(opts =>
    {
        opts.DefaultQuality = 90;              // una de Qualities, por defecto 75
        opts.Formats = ["image/webp"];         // formatos de salida preferidos
        opts.CacheTtlSeconds = 14400;          // por defecto 4 horas
        opts.MaxSourceSize = 10 * 1024 * 1024; // por defecto 10 MB
    });
});

app.UseStaticFiles();
app.MapUI();   // mapea /_equantic/image
```

## El contrato

```text
GET /_equantic/image?url=<path>&w=<width>&q=<quality>
```

| Parámetro | Regla |
| --- | --- |
| `url` | Obligatorio. Tiene que empezar por `/` y no puede contener `..`, así que no puede salir del content root. |
| `w` | Obligatorio. Tiene que ser uno de `DeviceSizes` o `ImageSizes`, o la respuesta es **400** nombrando los valores permitidos. |
| `q` | Opcional, de 1 a 100, redondeada a la más cercana de `Qualities` (*Desde 0.2.0-preview.68*). Cae a `DefaultQuality`. |

El formato de la respuesta se negocia desde la cabecera `Accept` de la petición contra `Formats`, con
una alternativa que el navegador siempre puede leer. Un fallo de caché redimensiona, convierte y
escribe el resultado en `CacheDirectory`; un acierto sirve los bytes cacheados con
`Cache-Control: public, max-age=<CacheTtlSeconds>`. Una fuente más grande que `MaxSourceSize` se
rechaza en lugar de decodificarse, quien sea quien la entregue: el optimizador y el generador de
placeholders dejan de leer en el presupuesto, así que un stream que abre quien llama queda sujeto a él
igual que un archivo bajo `wwwroot`.

### Qué lee, y qué vuelve

Una fuente se lee cuando sus bytes son un JPEG, un PNG, un GIF, un WebP o un BMP, diga lo que diga su
nombre. Un `.tiff` se rechaza antes de abrirse, y un archivo que el optimizador no puede leer, o uno
cuya cabecera pide más de 16.383 × 16.383 píxeles, se responde con **400** sin decodificar un solo
píxel. El optimizador corre sobre SkiaSharp, y sus nativos para Linux, macOS y Windows vienen con el
paquete, así que no hay nada que instalar ni clave de licencia que fijar.

- **Orientación.** La orientación que grabó una cámara se aplica a los píxeles, así que `w` es el
  ancho tal como se muestra, y `ImageOptimizer.GetDimensionsAsync` responde el tamaño tal como se
  muestra.
- **Animación.** Un GIF o un WebP animado se sirve tal cual, con su propio content type, igual que
  sirve uno el optimizador de Next.js: ningún codificador de aquí escribe fotogramas.
- **La respuesta.** Es uno de los formatos que escribe un codificador de aquí, así que `Formats`
  acepta `image/webp`, `image/png` e `image/jpeg`, y cualquier otro, `image/avif` incluido, detiene la
  aplicación al arrancar. Los píxeles son sRGB y no llevan perfil de color, que un navegador lee como
  sRGB.

## Opciones

| Opción | Por defecto | Significado |
| --- | --- | --- |
| `DefaultQuality` | `75` | La calidad cuando la petición no lo dice. |
| `Qualities` | `50, 75, 90, 100` | Las calidades en que codifica; la `q` de una petición se redondea a la más cercana, así que un archivo no es una copia por `q` (*Desde 0.2.0-preview.68*). `DefaultQuality` es una de ellas. |
| `DeviceSizes` | `640, 750, 828, 1080, 1200, 1920, 2048, 3840` | Anchos para imágenes a todo lo ancho. |
| `ImageSizes` | `32, 48, 64, 96, 128, 256, 384` | Anchos para imágenes más pequeñas que el viewport. |
| `Formats` | `image/webp` | Formatos de salida, el mejor primero: `image/webp`, `image/png`, `image/jpeg`. |
| `CacheTtlSeconds` | `14400` | Lo que la respuesta le dice al navegador. |
| `CacheDirectory` | `<temp>/equantic-images-<user>/<app>` (*Desde 0.3.0-preview.3*) | Donde viven los resultados codificados. |
| `MaxCacheSize` | `512 MiB` | Lo máximo que la caché guarda en disco; pasado eso, se van las copias más antiguas (*Desde 0.2.0-preview.68*). Hay una copia por archivo, se escriba como se escriba la url. |
| `MaxSourceSize` | `10 MB` | Por encima de esto una fuente se rechaza, la lea el endpoint o la entregue quien llama. |

### Ajustes por entorno

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

Cada opción se lee también de la configuración, y lo que dice `UseImageOptimization` prevalece sobre ella:

```json
"Eq": {
  "Images": {
    "Qualities": [ 60, 80 ],
    "DefaultQuality": 80,
    "CacheDirectory": "/var/cache/acme/images"
  }
}
```

Una lista que la sección nombra toma el lugar de la predeterminada. Un `CacheDirectory` relativo queda bajo la raíz de
contenido de la app, y sin ninguno las copias van a una carpeta propia de la app bajo la carpeta temporal del sistema,
que ningún otro usuario de la máquina puede abrir, así que una app publicada no necesita ningún ajuste para guardarlas.
El servidor escribe en el log la carpeta que usa, y una carpeta en la que no puede escribir cuesta solo las copias: cada
imagen se optimiza entonces para la petición que la pide.
Un valor que el optimizador no puede recibir detiene la app al arrancar, con un error que nombra su clave.

## Placeholders con desenfoque

`BlurPlaceholderGenerator` convierte un stream o un archivo en una data URL diminuta en base64.
Resuelto desde los servicios que registra `UseImageOptimization`, o inyectado, no lee ninguna fuente
más allá del `MaxSourceSize` de la aplicación:

```csharp
var placeholders = app.Services.GetRequiredService<BlurPlaceholderGenerator>();
var placeholder = await placeholders.GenerateFromFileAsync("wwwroot/images/hero.jpg");
```

Es un ayudante independiente por la misma razón que lo es el endpoint: el vocabulario no tiene
ninguna propiedad de placeholder a la que entregarle el resultado.

## Ver también

- [Componentes](Components-es): el resto del vocabulario
- [Design System](DesignSystem-es): los tokens, incluido el par de `ColorToken` que `DarkSource` refleja
- [Estilos](Styling-es): el `HtmlElement` y la vía de escape solo de web
