# Analytics y Google Tag Manager

> 🌐 Esta página en: [English](Analytics) · [Português](Analytics-pt-BR) · **Español** · [Français](Analytics-fr) · [Deutsch](Analytics-de)

Analytics en eQuantic.UI es una **capacidad**, no un script que se pega: una página pide `IAnalytics`
igual que pide una cámara, y nunca llega a saber quién está escuchando. El paquete
`eQuantic.UI.Gtm` es un INSTALADOR: una llamada conecta un contenedor de Google Tag Manager a esa
capacidad, de punta a punta.

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="interface IAnalytics" src="src/eQuantic.UI.Primitives" -->

---

## Instalación

```csharp
using eQuantic.UI.Gtm;

builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));
```

Esa única llamada instala tres cosas en el shell de HTML:

1. **El fragmento oficial del contenedor**: los mismos bytes que documenta Google, parametrizados
   solo donde GTM mismo los plantilla.
2. **La declaración del instalador** (`window.__EQ_ANALYTICS__`): lo que arma la realización de
   `IAnalytics` del runtime. Sin un instalador, el seguimiento es una no-operación silenciosa por
   diseño.
3. **Vistas de página en la SPA**: el router del cliente anuncia cada navegación confirmada
   (`eq:navigate`), y el shell la convierte en pushes de `page_view` que llevan `page_path` y
   `page_title`, los nombres de campo propios de GA4. El contenedor ve la carga inicial por sí mismo;
   estas son las navegaciones que no puede ver.

El contenedor en sí carga cuando el visitante consiente, salvo que la app diga otra cosa: ver la
sección de consentimiento más abajo.

El id del contenedor se valida **al arrancar**: un id con una errata instala un contenedor que no
recoge nada en silencio, y eso se descubre en el informe vacío del mes siguiente, así que negarse
pronto es el fallo más amable.

## Seguimiento desde una página

```csharp
public override VisualNode Build(ComponentContext context)
{
    _analytics = context.GetService<IAnalytics>();
    // …
}

private async Task Submit()
{
    // …después de que el servidor dijo sí:
    _analytics?.Track("sign_up");
    _analytics?.Track("purchase", new Dictionary<string, object?>
    {
        ["value"] = 42,
        ["currency"] = "EUR",
    });
}
```

`Track` es fire-and-forget por contrato, porque analytics nunca debe hacer esperar a una página. Los
nombres de evento son TU vocabulario (`sign_up`, `begin_checkout`); el framework nunca inventa
ninguno ni le pone prefijo. En el servidor la misma llamada es una no-operación: el SSR no es un
usuario, y una página que rastreara durante el renderizado contaría a sus propios crawlers.

## Un contenedor por aplicación, a propósito

Un contenedor de GTM se carga en el DOCUMENTO y nunca se descarga, así que en una SPA un "contenedor
por página" no puede existir. La variación por ruta es para lo que están los **propios triggers** del
contenedor: el `page_view` automático lleva `page_path` precisamente para que marketing pueda
disparar tags por ruta sin que la aplicación cambie, que es todo el sentido de un gestor de tags.

Lo que sí existe es el caso de agencia más cliente: llama a `UseGtm` una vez por contenedor. La
segunda llamada añade solo su fragmento; los dos van sobre el **mismo dataLayer** (la regla propia de
GTM para varios contenedores, aplicada al arrancar).

## Opciones

```csharp
.UseGtm("GTM-XXXXXXX", gtm =>
{
    gtm.DataLayerName = "eqData";         // cuando otro script ya es dueño de `dataLayer`
    gtm.TrackSpaPageViews = false;        // el contenedor usa el trigger de historial de GA4
    gtm.EnvironmentAuth = "auth…";        // entornos de GTM (gtm_auth / gtm_preview)
    gtm.EnvironmentPreview = "env-9";
    gtm.RequireConsent = false;           // carga el contenedor sin preguntar antes (el consentimiento es el predeterminado)
})
```

Apaga `TrackSpaPageViews` cuando el contenedor rastrea los cambios de historial él mismo, o la
misma navegación se cuenta dos veces.

### Ajustes por entorno

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class GtmOptionsValidator" src="src/eQuantic.UI.Gtm" -->

Cada ajuste se lee también de la configuración, así que un despliegue de staging carga su propio entorno de GTM con la
misma compilación:

```json
"Eq": {
  "Gtm": {
    "EnvironmentAuth": "auth…",
    "EnvironmentPreview": "env-9"
  }
}
```

`Eq:Gtm` habla de todos los contenedores, y `Eq:Gtm:Containers:GTM-XXXXXXX` de ese. Lo que dice `UseGtm` prevalece sobre
ambos. La mitad de un entorno, un data layer sin nombre, o un entorno dicho de dos contenedores detiene la app al
arrancar, con un error que nombra el ajuste.

## Consentimiento (GDPR / LGPD)

> **Estado: entregado en la 0.2.0-preview.46.**

<!-- eq:since-pending symbol="public bool RequireConsent" src="src/eQuantic.UI.Gtm", añadir la
     marca Since cuando se etiquete la versión que contiene el gating de consentimiento -->

Las dos regulaciones dicen lo mismo sobre las cookies de analytics: **no se fija nada hasta que quien
visita dice sí**, y un "no" se recuerda. Tres piezas hacen que eso sea verdad sin que la aplicación
escriba una línea de JavaScript:

- **`IConsent`**: una capacidad como cualquier otra (`context.GetService<IConsent>()`): `State` es
  `Unknown`, `Granted` o `Denied`; `Grant()` / `Deny()` guardan la respuesta. En la web vive en UNA
  cookie, `eq-consent`, durante un año, y un cambio se anuncia en el documento como `eq:consent`. En
  el servidor la misma cookie se LEE de la petición, así que la primera pintura de quien vuelve no
  lleva banner alguno, y la pasada de SSR sabe la respuesta que guarda el navegador.
- **`CookieConsent(policyHref)`**: el cartel que pregunta. Se dibuja solo mientras la respuesta es
  desconocida, y se va en el momento en que se da; dos botones (aceptar / rechazar) y el enlace a la
  política de privacidad, todo localizado (EN, pt-BR, es) y cada parte sobrescribible con un nodo de la propia app. Es un cartel,
  no una capa: ponlo donde el shell quiera (un `Pinned` al fondo de la página es su casa habitual).
- **`UseGtm(id)`**: el instalador condiciona el contenedor a la respuesta.
  El head declara los valores por defecto de `denied` del Consent Mode de Google, y el script del
  contenedor se descarga solo cuando la cookie dice `granted`, o en el momento en que `eq:consent` lo
  dice. Quien rechaza o nunca responde no descarga **ningún gestor de tags**. Las llamadas a `Track()`
  hechas mientras tanto se quedan en el array del dataLayer, que el contenedor reproduce si el
  consentimiento llega después.

```csharp
builder.Services.AddUI(o => o.ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));

// en algún sitio que cada página renderice, al fondo de su shell:
Pinned(CookieConsent("/privacy"))
```

Activado por defecto: un `UseGtm` simple espera la respuesta, con todas las señales en `denied` hasta
entonces, así que la tarjeta y una página de política detrás del enlace van con él, porque una tarjeta de
consentimiento sin una política detrás es una promesa que el sitio no puede cumplir. Una app a cuyos
visitantes no cubre ninguna regla de consentimiento lo dice con `gtm.RequireConsent = false`.

En HTTPS la respuesta se guarda en `__Host-eq-consent`, una cookie que solo el host de la propia
página puede escribir; una página servida en HTTP, como en desarrollo, la guarda en `eq-consent`. Un
rechazo después de una aceptación devuelve todas las señales de Consent Mode a `denied` en la página.
Una aceptación activa solo `analytics_storage`; una app cuya tarjeta pide publicidad también nombra esas
señales: `gtm.ConsentGrants = GtmConsentSignals.All`.

### Los textos de la tarjeta son nodos

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? Reject" src="src/eQuantic.UI.Components" -->

Los cinco textos de la tarjeta (`title`, `content`, `accept`, `reject` y `policy`) son parámetros del constructor, cada
uno un nodo. Dejado en nulo, cada uno sigue siendo el valor localizado por defecto del SDK, así que la tarjeta sin
argumentos dice lo que siempre dijo. Un nodo de la propia app puede llevar un enlace en el texto de la tarjeta.

```csharp
Pinned(CookieConsent("/privacy", content: Row(children: ["We use cookies. ", Link("/terms", "Terms")])))
Pinned(CookieConsent("/privacy", accept: "Allow all", reject: "Only essential"))
```

## Lo que está deliberadamente ausente

- **El iframe `<noscript>`** de las instrucciones de instalación de Google. Mide a usuarios cuyos
  navegadores no corren JavaScript, y tal usuario no recibe aplicación alguna aquí: no hay nada que
  medir.
- **Una realización nativa.** `IAnalytics` se resuelve a una no-operación en una ventana de Photon
  hoy; los puentes de analytics móviles se suman con la vía nativa.

---

## Relacionado

- [Integración con el servidor](ServerIntegration-es): `AddUI`, el shell, y de dónde cuelga `UseGtm`.
- [Capacidades](Capabilities-es): el patrón de pedir-por-interfaz que sigue `IAnalytics`.
