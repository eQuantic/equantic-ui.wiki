# Image

> 🌐 This page in: **English** · [Português](Image-pt-BR) · [Español](Image-es) · [Français](Image-fr) · [Deutsch](Image-de)

A bitmap in an **explicitly sized slot**. The size is a constructor argument and not a hint,
because layout can never infer extent from a source it has not decoded, and a slot that waits for the
network is a page that reflows in front of the reader.

```csharp
Image("/images/hero.jpg", 640, 360, label: "The team at the 2026 offsite")
```

Written with the factory, like the rest of the vocabulary. The same call realizes on the web and on
Photon; nothing in it names a target.

## The slot

| Parameter | Type | Meaning |
| --- | --- | --- |
| `source` | `string` | Where the artwork is. A path the target can fetch. |
| `width` | `float` | The slot's width, in density-independent pixels. |
| `height` | `float` | The slot's height. |
| `fit` | `ImageFit` | How the artwork fills the slot. `Cover` by default. |
| `label` | `string` | What a screen reader says. **Empty means decorative**, which is the HTML rule and holds on both targets. |
| `darkSource` | `string?` | The artwork for DARK mode, when one image cannot serve both. |
| `cornerRadius` | `CornerRadii` | Per-corner radius; the artwork is clipped to it. |
| `focalPoint` | `Point?` | The point of the picture its slot holds; the centre when left out. |
| `zoom` | `float` | How much closer than its fit the picture is drawn; 1, the fit, by default. |

```csharp
Image("/brand/wordmark.svg", 180, 40,
    label: "",            // decorative: the name beside it already says it
    darkSource: "/brand/wordmark-white.svg",
    cornerRadius: new CornerRadii(8))
```

## Sized by layout

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public sealed record ImageSource" src="src/eQuantic.UI.Primitives" -->

`width` and `height` are each a `SizeValue`: a number of dp, `SizeValue.Fill`, the window less an inset
(`SizeValue.WindowMinus`), or left out. `source` is an `ImageSource`, which holds where the picture is and,
when it is known, the size its file states. A `string` still converts to one that states no size, so this
release reads the `source`, `width` and `height` rows of the table above as these types.

```csharp
Image(Images.Hero, SizeValue.Fill, aspectRatio: 4f / 5)   // the column's width at 4:5, the photograph covering it
Image(Images.BrandLogo, height: 28, label: "Acme")        // the width follows from the file's own aspect
Image(photoUrl, SizeValue.Fill, aspectRatio: 4f / 3)      // an address known only when the code runs
```

The box follows from the two sizes and an aspect, its width over its height, and never from the decoded file.
The aspect is `aspectRatio` when you declare it, and the source's own otherwise.

| What you give | The box |
| --- | --- |
| Both sizes | Those. `fit`, `focalPoint` and `zoom` draw the picture in it. |
| One size | The other is that size over, or times, the aspect. |
| Neither | The source's own size, in dp. |

A `Fill` on an axis its parent does not bound is derived as an axis left out is, and is 0 where no aspect is
known. `image.HeightAt(width)` and `image.WidthAt(height)` answer the other side, and `Avatar`'s `imageSource`
takes an `ImageSource` too.

A `string` states no size, so give it both sizes, or one and an `aspectRatio`, or use a source that states its
size: a member of [`Images`](#the-images-catalog), or `new ImageSource(location, width, height)`. A box that
needs an aspect or a size nobody states is refused where the image is built, with an `ArgumentException` that
names the source, on the server and in the browser alike. Where the source is a string constant, the build
says it first ([`EQ3109`](Diagnostics)).

The box is laid out before the file arrives, so the page does not move when it does. One case still does: a
width that fills inside a parent that takes its width from its content, such as a hugging row inside a hugging
column. In a browser it stands at 0 until the file arrives.

Every image is a block. One of a fixed size keeps it on a row or a column that overflows, and one that fills
gives room back. A `darkSource` is drawn in the light artwork's box: where a side is derived from the files
and the two shapes differ, the image is refused, and declaring `aspectRatio` or both sizes settles it.

## The Images catalog

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static class ImageCatalog" src="src/eQuantic.UI.Native.Build" -->

The build of a web app (`eQuantic.UI.Sdk`) reads the header of every PNG, JPEG, GIF, WebP, AVIF and SVG under
`wwwroot` and writes a class, `Images`, with one `ImageSource` per file: the address it is served at and the
size it states, turned as a browser shows it. A screen names a member and writes no `using`:

```csharp
Image(Images.Hero, SizeValue.Fill)   // wwwroot/images/hero.jpg
```

A member is named after the file's path under `wwwroot`, without its extension, and a first folder named
`images` is left out: `images/hero.jpg` is `Images.Hero`, `brand/logo-dark.svg` is `Images.BrandLogoDark`.
Of two files that would take one name, the second gets none.

A file that gets no member, because its size cannot be read or its name cannot be used, gets a warning that says
why ([`EQ4016`](Diagnostics)), and a symbolic link gets neither. Neither does a picture the project
takes out of its content (`<Content Remove="wwwroot/drafts/**" />`), which the published app does not have. A picture you
delete takes its member with it, so a screen that still names it fails to compile. The catalog is in the
app's root namespace, and `EqImagesNamespace` moves it. The Photon SDK writes no catalog:
a native app states a size with `new ImageSource(location, width, height)`.

A page that names a member carries the whole class to the browser, so the address of every picture under
`wwwroot` can be read there. A picture nobody should find yet does not belong in that folder.

## Fit

| `ImageFit` | What it does |
| --- | --- |
| `Cover` | Center-crop fill. The default, and what a photograph wants. |
| `Contain` | Letterboxed inside the slot, whole source visible. |
| `Stretch` | Distorting fill. Reserved for art that tolerates it. |

## Framing: a focal point and a zoom

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="Point FocalPoint" src="src/eQuantic.UI.Primitives" -->

```csharp
Image("/photos/ana.jpg", 220, 220, ImageFit.Cover, "Ana at the counter",
    cornerRadius: new CornerRadii(110),
    focalPoint: new Point(0.3f, 0.7f),
    zoom: 1.5f)
```

A photograph cropped into a circle keeps its subject only if something says where the subject is.
`FocalPoint` is that point, as fractions of the picture from its top-left corner (0 to 1 on each axis):
the picture's point at that fraction stands at the same fraction of the slot, so `(0.3, 0.7)` keeps a
face that sits low and to the left in the frame, whatever the fit crops. The centre, the default, is
the crop the fit makes on its own. `Zoom` draws the picture closer than its fit, around the same point:
1, the default, is the fit, and 1.5 draws it half as large again. The focal point keeps its place, so a
zoomed picture still fills its slot and never shows past its own edge. A focal point outside 0 to 1,
or a zoom below 1, throws when the image is built, naming `focalPoint` or
`zoom`.

On the web the focal point is `object-position`, and a zoom is a `scale` around a `transform-origin` at
the same point, inside a frame of the slot's size that clips the picture and carries the radius. The
server writes all of it, so hydration changes nothing, and an image that sets neither writes none of
it. Photon places and zooms the picture by the same two rules. *How does Flutter solve it?*
`Image.alignment` with a `FractionalOffset`, and a `Transform.scale` around it.

## Dark artwork is a PAIR, not a branch

A wordmark drawn in ink for light surfaces and in white for dark ones cannot be one file. Colors
solve this with a [`ColorToken`](DesignSystem) pair; artwork cannot, so the pair lives on the node
and the realizer resolves it the same way: **no branch in app code, and no mode question asked at
paint time**.

On the web both sources ship and CSS shows one, following the OS preference *and* the app's own
forced mode, which the theme controller stamps as `data-theme`. Photon draws the artwork of the
window's mode, and a mode switched with the window open draws the other; each artwork is decoded once
(*Since 0.2.0-preview.75*).

## What each target draws

**Web**: an `<img>` with the slot's width and height, `object-fit` from `Fit`, `border-radius` from
`CornerRadius`, `src` from `Source` and `alt` from `Label`.

**Photon**: the platform's own decoder reads the source (ImageIO and CoreGraphics on Apple, WIC on
Windows), and the engine draws it with the same fit, radius, focal point and zoom. A source it cannot
read draws a `SurfaceSubtle` placeholder box under the same radius, so the shape of the page is the
same on both targets even while the pixels are not. An image whose pixels an array cannot hold, more
than 2 GiB of RGBA (about 23,170 by 23,170 pixels), is refused before anything is allocated, with a
`NotSupportedException` that names its size, rather than decoded short (*Since 0.2.0-preview.75*).

v1 fences, shared by both: nine-slice, the loading and error states, and the decode crossfade join
with the asset and animation systems rather than arriving on this node.

---

# Server-side image optimization

`eQuantic.UI.Images` adds an **endpoint**: a standalone service that resizes, re-encodes and caches
images on demand.

**Read this first, because the shape of the feature is not what it looks like.** The endpoint is
not wired to the `Image` node. Nothing in the vocabulary asks it for a resized variant, and the node
has no quality, srcset or opt-in property. What ships is the service; pointing
something at it is the caller's move today.

## Enabling it

```csharp
builder.Services.AddUI(options =>
{
    options.UseImageOptimization(opts =>
    {
        opts.DefaultQuality = 90;              // one of Qualities, default 75
        opts.Formats = ["image/webp"];         // preferred output formats
        opts.CacheTtlSeconds = 14400;          // default 4 hours
        opts.MaxSourceSize = 10 * 1024 * 1024; // default 10 MB
    });
});

app.UseStaticFiles();
app.MapUI();   // maps /_equantic/image
```

## The contract

```text
GET /_equantic/image?url=<path>&w=<width>&q=<quality>
```

| Parameter | Rule |
| --- | --- |
| `url` | Required. Must start with `/` and must not contain `..`, so it cannot leave the content root. |
| `w` | Required. Must be one of `DeviceSizes` or `ImageSizes`, or the answer is **400** naming the allowed values. |
| `q` | Optional, 1–100, rounded to the nearest of `Qualities` (*Since 0.2.0-preview.68*). Falls back to `DefaultQuality`. |

The response format is negotiated from the request's `Accept` header against `Formats`, with a
fallback the browser can always read. A miss resizes, converts and writes the result to
`CacheDirectory`; a hit serves the cached bytes with `Cache-Control: public, max-age=<CacheTtlSeconds>`.
A source larger than `MaxSourceSize` is refused rather than decoded, whoever hands it over: the
optimizer and the placeholder generator stop reading at the budget, so a stream a caller opens is
held to it as a file under `wwwroot` is.

### What it reads, and what comes back

A source is read when its bytes are a JPEG, PNG, GIF, WebP or BMP, whatever its name says. A
`.tiff` is refused before it is opened, and a file the optimizer cannot read, or one whose header
asks for more than 16,383 × 16,383 pixels, is answered **400** with no pixel decoded. The optimizer
runs on SkiaSharp, and its natives for Linux, macOS and Windows come with the package, so there is
nothing to install and no license key to set.

- **Orientation.** The orientation a camera recorded is applied to the pixels, so `w` is the width
  as displayed, and `ImageOptimizer.GetDimensionsAsync` answers the size as displayed.
- **Animation.** An animated GIF or WebP is served as it is, with its own content type, as the
  Next.js optimizer serves one: no encoder here writes frames.
- **The response.** It is one of the formats an encoder here writes, so `Formats` takes
  `image/webp`, `image/png` and `image/jpeg`, and any other, `image/avif` included, stops the app at
  startup. The pixels are sRGB and carry no colour profile, which a browser reads as sRGB.

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| `DefaultQuality` | `75` | Quality when the request does not say. |
| `Qualities` | `50, 75, 90, 100` | The qualities it encodes at; a request's `q` is rounded to the nearest, so one file is not a copy per `q` (*Since 0.2.0-preview.68*). `DefaultQuality` is one of them. |
| `DeviceSizes` | `640, 750, 828, 1080, 1200, 1920, 2048, 3840` | Widths for full-width images. |
| `ImageSizes` | `32, 48, 64, 96, 128, 256, 384` | Widths for smaller-than-viewport images. |
| `Formats` | `image/webp` | Output formats, best first: `image/webp`, `image/png`, `image/jpeg`. |
| `CacheTtlSeconds` | `14400` | What the response tells the browser. |
| `CacheDirectory` | `<temp>/equantic-images-<user>/<app>` (*Since 0.3.0-preview.3*) | Where the encoded results live. |
| `MaxCacheSize` | `512 MiB` | The most the cache keeps on disk; past it, the oldest copies go (*Since 0.2.0-preview.68*). A copy is kept per file, whatever the url's spelling. |
| `MaxSourceSize` | `10 MB` | Above this a source is refused, read by the endpoint or handed over by a caller. |

### Settings per environment

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

Every option is read from the configuration too, and what `UseImageOptimization` says stands over it:

```json
"Eq": {
  "Images": {
    "Qualities": [ 60, 80 ],
    "DefaultQuality": 80,
    "CacheDirectory": "/var/cache/acme/images"
  }
}
```

A list the section names takes the place of the default one. A relative `CacheDirectory` is under the app's content root,
and with none the copies go to a folder of the app's own under the system's temporary folder, which no other user of the
machine can open, so a published app needs no setting to keep them. The server logs the folder it uses, and a folder it
may not write to costs the copies alone: each image is then optimized for the request that asks for it. A value the optimizer cannot take stops the app at start,
with an error that names its key.

## Blur placeholders

`BlurPlaceholderGenerator` turns a stream or a file into a tiny base64 data URL. Resolved from the
services `UseImageOptimization` registers, or injected, it reads no source past the app's
`MaxSourceSize`:

```csharp
var placeholders = app.Services.GetRequiredService<BlurPlaceholderGenerator>();
var placeholder = await placeholders.GenerateFromFileAsync("wwwroot/images/hero.jpg");
```

It is a standalone helper for the same reason the endpoint is: the vocabulary has no placeholder
property to hand the result to.

## See Also

- [Components](Components): the rest of the vocabulary
- [Design System](DesignSystem): tokens, including the `ColorToken` pair `DarkSource` mirrors
- [Styling](Styling): `HtmlElement` and the web-only escape hatch
