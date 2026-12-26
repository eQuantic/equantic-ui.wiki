# Image

> 🌐 Cette page en : [English](Image) · [Português](Image-pt-BR) · [Español](Image-es) · **Français** · [Deutsch](Image-de)

Un bitmap dans un **emplacement explicitement dimensionné**. La taille est un argument du
constructeur et non une indication, parce que le layout ne peut jamais inférer l'étendue d'une source
qu'il n'a pas décodée, et un emplacement qui attend le réseau est une page qui se réagence sous les
yeux de la lectrice.

```csharp
Image("/images/hero.jpg", 640, 360, label: "The team at the 2026 offsite")
```

Écrit avec la factory, comme le reste du vocabulaire. Le même appel se réalise sur le web et sur
Photon ; rien dedans ne nomme une cible.

## L'emplacement

| Paramètre | Type | Sens |
| --- | --- | --- |
| `source` | `string` | Où se trouve l'illustration. Un chemin que la cible peut récupérer. |
| `width` | `float` | La largeur de l'emplacement, en pixels indépendants de la densité. |
| `height` | `float` | La hauteur de l'emplacement. |
| `fit` | `ImageFit` | Comment l'illustration remplit l'emplacement. `Cover` par défaut. |
| `label` | `string` | Ce qu'un lecteur d'écran dit. **Vide signifie décoratif**, ce qui est la règle HTML et tient sur les deux cibles. |
| `darkSource` | `string?` | L'illustration pour le mode SOMBRE, quand une seule image ne peut pas servir les deux. |
| `cornerRadius` | `CornerRadii` | Le rayon par coin ; l'illustration y est rognée. |
| `focalPoint` | `Point?` | Le point de l'image que l'emplacement tient ; le centre s'il est omis. |
| `zoom` | `float` | De combien plus près que son fit l'image est dessinée ; 1, le fit, par défaut. |

```csharp
Image("/brand/wordmark.svg", 180, 40,
    label: "",            // décoratif : le nom à côté le dit déjà
    darkSource: "/brand/wordmark-white.svg",
    cornerRadius: new CornerRadii(8))
```

## Dimensionnée par le layout

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public sealed record ImageSource" src="src/eQuantic.UI.Primitives" -->

`width` et `height` sont chacun un `SizeValue` : un nombre de dp, `SizeValue.Fill`, la fenêtre moins un retrait
(`SizeValue.WindowMinus`), ou omis. `source` est un `ImageSource`, qui tient l'emplacement de l'image et, quand
on la connaît, la taille que son fichier déclare. Une `string` se convertit toujours en une source sans taille,
si bien qu'à partir de cette release les lignes `source`, `width` et `height` du tableau ci-dessus se lisent
avec ces types.

```csharp
Image(Images.Hero, SizeValue.Fill, aspectRatio: 4f / 5)   // la largeur de la colonne en 4:5, la photographie la couvrant
Image(Images.BrandLogo, height: 28, label: "Acme")        // la largeur découle de l'aspect du fichier
Image(photoUrl, SizeValue.Fill, aspectRatio: 4f / 3)      // une adresse connue seulement à l'exécution
```

La boîte découle des deux tailles et d'un aspect, la largeur sur la hauteur, et jamais du fichier décodé.
L'aspect est `aspectRatio` quand vous le déclarez, et celui de la source sinon.

| Ce que vous donnez | La boîte |
| --- | --- |
| Les deux tailles | Celles-là. `fit`, `focalPoint` et `zoom` y dessinent l'image. |
| Une taille | L'autre est cette taille divisée, ou multipliée, par l'aspect. |
| Aucune | La taille de la source elle-même, en dp. |

Un `Fill` sur un axe que le parent ne borne pas se déduit comme un axe omis, et vaut 0 quand aucun aspect
n'est connu. `image.HeightAt(width)` et `image.WidthAt(height)` répondent l'autre côté, et l'`imageSource`
d'`Avatar` prend lui aussi un `ImageSource`.

Une `string` ne déclare aucune taille : donnez les deux tailles, ou une et un `aspectRatio`, ou une source qui
déclare la sienne, un membre d'[`Images`](#le-catalogue-images) ou `new ImageSource(location, width, height)`.
Une boîte qui a besoin d'un aspect ou d'une taille que personne ne déclare est refusée là où l'image est
construite, avec une `ArgumentException` qui nomme la source, sur le serveur comme dans le navigateur. Quand
la source est une constante `string`, la compilation le dit d'abord ([`EQ3109`](Diagnostics-fr)).

La boîte est mise en page avant l'arrivée du fichier, si bien que la page ne bouge pas quand il arrive. Un cas
bouge encore : une largeur qui remplit dans un parent qui tire sa largeur de son contenu, comme une ligne
ajustée au contenu dans une colonne ajustée au contenu. Dans un navigateur, elle reste à 0 jusqu'à l'arrivée
du fichier.

Toute image est un bloc. Une image de taille fixe la garde sur une ligne ou une colonne qui déborde, et une
image qui remplit rend de la place. Un `darkSource` se dessine dans la boîte de l'illustration claire : quand
un côté se déduit des fichiers et que les deux formes diffèrent, l'image est refusée, et déclarer
`aspectRatio` ou les deux tailles règle la question.

## Le catalogue Images

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static class ImageCatalog" src="src/eQuantic.UI.Native.Build" -->

La compilation d'une application web (`eQuantic.UI.Sdk`) lit l'en-tête de chaque PNG, JPEG, GIF, WebP, AVIF
et SVG sous `wwwroot` et écrit une classe, `Images`, avec un `ImageSource` par fichier : l'adresse à laquelle
il est servi et la taille qu'il déclare, tournée comme un navigateur la montre. Un écran nomme un membre sans
écrire de `using` :

```csharp
Image(Images.Hero, SizeValue.Fill)   // wwwroot/images/hero.jpg
```

Un membre porte le nom du chemin du fichier sous `wwwroot`, sans son extension, et un premier dossier nommé
`images` est omis : `images/hero.jpg` est `Images.Hero`, `brand/logo-dark.svg` est `Images.BrandLogoDark`.
De deux fichiers qui prendraient le même nom, le second n'a pas de membre.

Un fichier qui reste sans membre, parce que sa taille ne peut pas être lue ou que son nom ne peut pas servir,
produit un avertissement qui dit pourquoi ([`EQ4016`](Diagnostics-fr)), et un lien symbolique n'a ni l'un ni l'autre.
Une image que le projet retire de son contenu (`<Content Remove="wwwroot/drafts/**" />`) non plus : l'application publiée ne l'a pas. Une image supprimée emporte son membre, si bien qu'un écran qui la nomme encore
ne compile plus. Le catalogue est dans l'espace de noms racine de l'application, et `EqImagesNamespace`
le déplace. Le SDK de Photon n'écrit pas de catalogue : une application native déclare la
taille avec `new ImageSource(location, width, height)`.

Une page qui nomme un membre emporte la classe entière dans le navigateur : l'adresse de chaque image sous
`wwwroot` peut donc y être lue. Une image que personne ne doit encore trouver n'a pas sa place dans ce dossier.

## Fit

| `ImageFit` | Ce qu'il fait |
| --- | --- |
| `Cover` | Remplissage avec rognage centré. Le défaut, et ce que veut une photographie. |
| `Contain` | En boîte à lettres dans l'emplacement, la source entière visible. |
| `Stretch` | Remplissage déformant. Réservé à l'art qui le tolère. |

## Cadrage : un point focal et un zoom

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="Point FocalPoint" src="src/eQuantic.UI.Primitives" -->

```csharp
Image("/photos/ana.jpg", 220, 220, ImageFit.Cover, "Ana at the counter",
    cornerRadius: new CornerRadii(110),
    focalPoint: new Point(0.3f, 0.7f),
    zoom: 1.5f)
```

Une photographie découpée en cercle ne garde son sujet que si quelque chose dit où il se trouve.
`FocalPoint` est ce point, en fractions de l'image depuis son coin supérieur gauche (0 à 1 sur
chaque axe) : le point de l'image à cette fraction se tient à la même fraction de l'emplacement,
donc `(0.3, 0.7)` garde un visage situé en bas à gauche dans le cadre, quoi que le fit coupe. Le
centre, la valeur par défaut, est le recadrage que le fit fait de lui-même. `Zoom` dessine l'image
plus près que ne le fait son fit, autour du même point : 1, la valeur par défaut, est le fit, et 1.5
la dessine une fois et demie plus grande. Le point focal garde sa place, donc une image zoomée
remplit toujours son emplacement et ne montre jamais au-delà de son propre bord. Un point focal hors
de 0 à 1, ou un zoom inférieur à 1, lève une exception quand l'image est construite, en
nommant `focalPoint` ou `zoom`.

Sur le web, le point focal est `object-position`, et un zoom est un `scale` autour d'un
`transform-origin` au même point, dans un cadre de la taille de l'emplacement qui découpe l'image et
porte le rayon. Le serveur écrit tout cela, donc l'hydratation ne change rien, et une image qui ne
définit ni l'un ni l'autre n'en écrit rien. Photon place et zoome l'image par
les deux mêmes règles. *Comment Flutter le résout-il ?* `Image.alignment` avec un
`FractionalOffset`, et un `Transform.scale` autour de lui.

## L'illustration sombre est une PAIRE, pas un branchement

Un logotype dessiné à l'encre pour les surfaces claires et en blanc pour les sombres ne peut pas être
un seul fichier. Les couleurs résolvent cela avec une paire de [`ColorToken`](DesignSystem-fr) ; les
illustrations ne peuvent pas, donc la paire vit sur le nœud et le réalisateur la résout de la même
façon : **aucun branchement dans le code de l'application, et aucune question de mode posée au moment
de peindre**.

Sur le web les deux sources partent et le CSS en montre une, en suivant la préférence du système
d'exploitation *et* le mode forcé par l'application elle-même, que le contrôleur de thème estampille
en `data-theme`. Photon dessine l'illustration du mode de la fenêtre, et un mode changé fenêtre ouverte dessine l'autre ; chaque illustration est décodée une seule fois (*Depuis 0.2.0-preview.75*).

## Ce que chaque cible dessine

**Web** : un `<img>` avec la largeur et la hauteur de l'emplacement, l'`object-fit` venu de `Fit`, le
`border-radius` venu de `CornerRadius`, le `src` de `Source` et l'`alt` de `Label`.

**Photon** : le décodeur de la plateforme elle-même lit la source (ImageIO et CoreGraphics sur Apple, WIC sur Windows), et le moteur la dessine avec le même fit, le même rayon, le même point focal et le même zoom. Une source qu'il ne peut pas lire dessine une boîte de placeholder `SurfaceSubtle` sous le même rayon, pour que la forme de la page soit la même sur les deux cibles même pendant que les pixels ne le sont pas. Une image dont les pixels ne tiennent pas dans un tableau, plus de 2 Gio de RGBA (environ 23 170 par 23 170 pixels), est refusée avant toute allocation, avec une `NotSupportedException` qui nomme sa taille, plutôt que décodée à moitié (*Depuis 0.2.0-preview.75*).

Limites de la v1, partagées par les deux : le nine-slice, les états de chargement et d'erreur, et le
fondu de décodage arrivent avec les systèmes d'assets et d'animation plutôt que sur ce nœud.

---

# Optimisation d'images côté serveur

`eQuantic.UI.Images` ajoute un **endpoint** : un service autonome qui redimensionne, réencode et met
en cache des images à la demande.

**Lisez ceci d'abord, parce que la forme de la fonctionnalité n'est pas celle qu'elle paraît.**
L'endpoint n'est pas câblé au nœud `Image`. Rien dans le vocabulaire ne lui demande une variante
redimensionnée, et le nœud n'a ni propriété de qualité, ni de srcset, ni d'opt-in. Ce qui est livré,
c'est le service ; pointer quelque chose vers lui est aujourd'hui l'affaire de l'appelant.

## L'activer

```csharp
builder.Services.AddUI(options =>
{
    options.UseImageOptimization(opts =>
    {
        opts.DefaultQuality = 90;              // l'une des Qualities, 75 par défaut
        opts.Formats = ["image/webp"];         // formats de sortie préférés
        opts.CacheTtlSeconds = 14400;          // 4 heures par défaut
        opts.MaxSourceSize = 10 * 1024 * 1024; // 10 Mo par défaut
    });
});

app.UseStaticFiles();
app.MapUI();   // mappe /_equantic/image
```

## Le contrat

```text
GET /_equantic/image?url=<path>&w=<width>&q=<quality>
```

| Paramètre | Règle |
| --- | --- |
| `url` | Obligatoire. Doit commencer par `/` et ne doit pas contenir `..`, il ne peut donc pas quitter le content root. |
| `w` | Obligatoire. Doit être l'une des `DeviceSizes` ou des `ImageSizes`, sinon la réponse est **400** en nommant les valeurs permises. |
| `q` | Facultatif, de 1 à 100, arrondi à la plus proche des `Qualities` (*Depuis 0.2.0-preview.68*). Retombe sur `DefaultQuality`. |

Le format de la réponse est négocié depuis l'en-tête `Accept` de la requête face à `Formats`, avec un
repli que le navigateur peut toujours lire. Un défaut de cache redimensionne, convertit et écrit le
résultat dans `CacheDirectory` ; un succès sert les octets en cache avec
`Cache-Control: public, max-age=<CacheTtlSeconds>`. Une source plus grande que `MaxSourceSize` est
refusée plutôt que décodée, qui que ce soit qui la remette : l'optimiseur et le générateur de
placeholders cessent de lire au budget, donc un flux qu'un appelant ouvre y est tenu comme un fichier
sous `wwwroot`.

### Ce qu'il lit, et ce qui revient

Une source est lue quand ses octets sont du JPEG, du PNG, du GIF, du WebP ou du BMP, quoi que dise son
nom. Un `.tiff` est refusé avant d'être ouvert, et un fichier que l'optimiseur ne peut pas lire, ou
dont l'en-tête demande plus de 16 383 × 16 383 pixels, reçoit un **400** sans qu'un pixel soit
décodé. L'optimiseur tourne sur SkiaSharp, et ses natifs pour Linux, macOS et Windows viennent avec
le paquet, il n'y a donc rien à installer et aucune clé de licence à poser.

- **Orientation.** L'orientation qu'un appareil a enregistrée est appliquée aux pixels, donc `w` est
  la largeur telle qu'affichée, et `ImageOptimizer.GetDimensionsAsync` répond la taille telle
  qu'affichée.
- **Animation.** Un GIF ou un WebP animé est servi tel quel, avec son propre content type, comme
  l'optimiseur de Next.js en sert un : aucun encodeur ici n'écrit d'images successives.
- **La réponse.** C'est l'un des formats qu'un encodeur ici écrit, donc `Formats` accepte
  `image/webp`, `image/png` et `image/jpeg`, et tout autre, `image/avif` compris, arrête
  l'application au démarrage. Les pixels sont en sRGB et ne portent aucun profil de couleur, ce qu'un
  navigateur lit comme du sRGB.

## Options

| Option | Défaut | Sens |
| --- | --- | --- |
| `DefaultQuality` | `75` | La qualité quand la requête ne la dit pas. |
| `Qualities` | `50, 75, 90, 100` | Les qualités auxquelles il encode ; le `q` d'une requête est arrondi à la plus proche, si bien qu'un fichier n'est pas une copie par `q` (*Depuis 0.2.0-preview.68*). `DefaultQuality` en fait partie. |
| `DeviceSizes` | `640, 750, 828, 1080, 1200, 1920, 2048, 3840` | Largeurs pour les images pleine largeur. |
| `ImageSizes` | `32, 48, 64, 96, 128, 256, 384` | Largeurs pour les images plus petites que le viewport. |
| `Formats` | `image/webp` | Formats de sortie, le meilleur d'abord : `image/webp`, `image/png`, `image/jpeg`. |
| `CacheTtlSeconds` | `14400` | Ce que la réponse dit au navigateur. |
| `CacheDirectory` | `<temp>/equantic-images-<user>/<app>` (*Depuis 0.3.0-preview.3*) | Où vivent les résultats encodés. |
| `MaxCacheSize` | `512 Mio` | Le plus que le cache garde sur disque ; au-delà, les copies les plus anciennes partent (*Depuis 0.2.0-preview.68*). Il y a une copie par fichier, quelle que soit l'écriture de l'url. |
| `MaxSourceSize` | `10 Mo` | Au-delà, une source est refusée, qu'elle soit lue par l'endpoint ou remise par un appelant. |

### Réglages par environnement

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

Chaque option est aussi lue dans la configuration, et ce que dit `UseImageOptimization` l'emporte sur elle :

```json
"Eq": {
  "Images": {
    "Qualities": [ 60, 80 ],
    "DefaultQuality": 80,
    "CacheDirectory": "/var/cache/acme/images"
  }
}
```

Une liste que la section nomme prend la place de celle par défaut. Un `CacheDirectory` relatif est sous la racine de
contenu de l'app, et sans lui les copies vont dans un dossier propre à l'app sous le dossier temporaire du système, qu'aucun
autre utilisateur de la machine ne peut ouvrir, donc une app publiée n'a besoin d'aucun réglage pour les garder. Le serveur
écrit dans son journal le dossier qu'il utilise, et un dossier où il ne peut pas écrire ne coûte que les copies : chaque
image est alors optimisée pour la requête qui la demande.
Une valeur que l'optimiseur ne peut pas recevoir arrête l'app au démarrage, avec une erreur qui nomme sa clé.

## Placeholders flous

`BlurPlaceholderGenerator` transforme un flux ou un fichier en une minuscule data URL en base64.
Résolu depuis les services qu'`UseImageOptimization` enregistre, ou injecté, il ne lit aucune source
au-delà du `MaxSourceSize` de l'application :

```csharp
var placeholders = app.Services.GetRequiredService<BlurPlaceholderGenerator>();
var placeholder = await placeholders.GenerateFromFileAsync("wwwroot/images/hero.jpg");
```

C'est une aide autonome pour la même raison que l'endpoint l'est : le vocabulaire n'a aucune
propriété de placeholder à qui remettre le résultat.

## Voir aussi

- [Composants](Components-fr) : le reste du vocabulaire
- [Design System](DesignSystem-fr) : les tokens, dont la paire de `ColorToken` que `DarkSource` reflète
- [Styles](Styling-fr) : l'`HtmlElement` et l'échappatoire uniquement web
