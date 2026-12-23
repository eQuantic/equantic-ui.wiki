# Wiki de documentación de eQuantic.UI

> 🌐 Esta página en: [English](Home) · [Português](Home-pt-BR) · **Español** · [Français](Home-fr) · [Deutsch](Home-de)

**eQuantic.UI** construye aplicaciones web solo con C#. Escribes un componente una sola vez, como una
clase C#: el servidor lo renderiza a HTML, el build compila esa misma clase a JavaScript para el
navegador y un motor experimental, [Photon](Photon-es), puede dibujarlo como una aplicación nativa en
escritorio y móvil. No hay JavaScript, CSS ni lenguaje de marcado que escribir, ni nada que instalar
aparte del SDK de .NET.

Una página es una clase C#:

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

`_count` es el estado de la página, `Build` describe lo que la página muestra y `SetState` cambia el
estado y vuelve a mostrar la página. El resto de esta documentación parte de ahí.

## Pruébalo primero

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)**: escribe un componente en C#,
pulsa Run y mira cómo se renderiza. Lo compila el mismo compilador que usa tu build, así que lo que
ves es lo que hace el framework. Nada que instalar.

El propio sitio, **[ui.equantic.tech](https://ui.equantic.tech)**, es una aplicación eQuantic.UI
construida con los paquetes de nuget.org.

## Por dónde empezar

La primera vez, léelas en este orden. Cada página parte de la anterior:

1. [Primeros pasos](GettingStarted-es): crea una aplicación, ejecútala y lee el código que te da la
   plantilla.
2. [Tutorial](Tutorial-es): construye una lista de tareas con inicio de sesión, paso a paso.
3. [Superficie declarativa](DeclarativeSurface-es): cómo se escribe una pantalla, con `Column`, `Row`,
   `Text`, `Button` y tus propios componentes.
4. [Componentes](Components-es): la biblioteca de componentes.
5. [Design System](DesignSystem-es) y [Estilos](Styling-es): aplica un tema a la aplicación y da estilo
   a una caja.
6. [Formularios](Forms-es): campos, validación y envío.
7. [Dónde corre tu código](WhereCodeRuns-es): qué corre en el navegador, y qué en el servidor.
8. [Rutas y navegación](Routing-es): páginas, enlaces, y cómo pasar de una a otra.
9. [Integración con el servidor](ServerIntegration-es): datos del servidor con Server Actions, y
   configuración.
10. [Seguridad](Security-es) e [Inicio de sesión](SignIn-es): quién puede abrir una página y llamar a
   una acción, y la página donde se inicia sesión.
11. [Pruebas](Testing-es): prueba un componente sin navegador.
12. [Despliegue](Deploy-es): publica la aplicación y ejecútala en un servidor.

La barra lateral mantiene ese orden y después las secciones que se abren cuando hacen falta: **Cómo
funciona** (la arquitectura, y qué significa escribir una sola vez), **Referencia** (el C# que corre
en el navegador, cada diagnóstico del build y los componentes especializados), **Otros destinos**
(aplicaciones nativas con Photon, y email), **Detalles internos** (cómo están construidos el
compilador y el runtime) y **Versiones** (qué trajo cada versión, qué le pide a tu código y qué viene
después).

## Dónde corre tu código

Conviene saberlo desde la primera página: los campos de una página, su `Build` y sus manejadores
corren en el **navegador**, compilados a partir de tu C#. El código que tiene que quedarse en el
servidor (una base de datos, un archivo, un secreto) va en un método marcado con `[ServerAction]`, al
que la página llama con `await` como si fuera local.
[Primeros pasos](GettingStarted-es#dónde-corre-tu-código) muestra uno, y
[Funciones de C# compatibles](SupportedFeatures-es) y [Diagnósticos](Diagnostics-es) dicen qué puede
ejecutar el navegador y qué rompe el build.

[Dónde corre tu código](WhereCodeRuns-es) lo cuenta entero, con un glosario de las palabras que la
documentación usa para ello.

## Marcas de versión

Una funcionalidad que llegó en una versión reciente lo dice bajo su encabezado, como *Desde
**0.2.0-preview.7***. Una sección sin marca es anterior a las marcas, no a la funcionalidad.

En el sitio de documentación, el menú de versión de arriba fija cada página a la versión que elijas.
Nada desaparece: cada sección que llegó después de esa versión dice qué versión la trae, así que una
sola lectura muestra lo que tiene tu versión y lo que añadiría actualizar. El [Changelog](Changelog)
lista cada versión, y [Actualizar de versión](Upgrading) lo que cada una te pide cambiar.

## Para colaboradores

Las marcas de versión se derivan de git, nunca se escriben de memoria:

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # el commit que lo añadió
git tag --contains $c --sort=v:refname | head -1                        # la primera versión que lo lleva
```

Cada marca se escribe **dos veces**, y es deliberado. La línea en cursiva es para quien lee esto en
GitHub; el comentario HTML a su lado es el mismo hecho en una forma que una máquina puede filtrar, y
aquí es invisible:

```markdown
*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` es aquello DE LO QUE se derivó la versión, para que la siguiente persona pueda volver a
ejecutar los dos comandos de arriba contra lo mismo en lugar de fiarse del número. `src` acota la
búsqueda cuando el nombre no es único, y `note` sustituye a `symbol` cuando ningún símbolo concreto
fija la respuesta.

Dónde está la marca es lo que cubre:

- **Bajo un encabezado**, cubre esa sección, hasta el siguiente encabezado del mismo nivel o
  superior. Es lo primero bajo el encabezado, y la única marca allí.
- **Antes de cualquier encabezado**, cubre la página entera, que es como una página que no existía
  en una versión anterior lo dice. `Storage`, `Analytics`, `Markdown` y `Mermaid` lo hacen hoy.
- **`<!-- eq:releases -->` antes de cualquier encabezado** hace de cada encabezado `## <version>` la
  marca de su propia sección, sin línea en cursiva, porque el encabezado ya nombra la versión. Solo el
  [Changelog](Changelog) lo usa, y un test rompe el build cuando el Changelog no tiene entrada para la
  versión con la que se construye el sitio.

Lo que una versión posterior añade a una sección es una subsección propia, con su encabezado y su
marca, y el texto anterior queda encima como estaba. El sitio le da la sección entera a la última marca
que hay en ella, esté donde esté, así que una marca a mitad de la sección le dice a quien lee en una
versión anterior que el texto de encima no está en la suya. Un test lee cada página en cada idioma, y
rompe el build nombrando cada marca que está en cualquier otro sitio.

El sitio las lee; un test rompe el build cuando el comentario y la línea en cursiva no coinciden.
Las marcas escritas dentro de una frase o en una celda de tabla son solo prosa, y todavía nada
filtra por ellas.

El índice [`docs/`](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md) del repositorio guarda las auditorías de arquitectura y los planes en marcha.
