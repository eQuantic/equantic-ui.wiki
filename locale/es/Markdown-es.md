# Markdown

> 🌐 Esta página en: [English](Markdown) · [Português](Markdown-pt-BR) · **Español** · [Français](Markdown-fr) · [Deutsch](Markdown-de)

*Desde **0.2.0-preview.26***  <!-- eq:since 0.2.0-preview.26 symbol="MarkdownParser" -->

Markdown, renderizado como el design system. Una llamada y un documento (una página de docs, una
respuesta de chat, una nota de versión) sale con el tema propio de la aplicación, porque cada bloque
baja a los componentes de los que la aplicación ya está hecha. No hay un segundo renderizador
"básico" del que desviarse: el aspecto por defecto **es** el tema por defecto, y
`MaterialTheme.FromSeed(…)` cambia la marca de un documento renderizado sin que nada más cambie.

```csharp
Markdown(source)

new Markdown(source)
{
    Style = new MarkdownTheme          // opcional; un miembro nulo queda con el del tema
    {
        Heading1 = TypeRole.Display,   // roles por nivel de encabezado
        CodeLineNumbers = true,        // gutter en el código con cerca (apagado por defecto)
        BlockGap = 18,                 // ritmo vertical entre bloques
    },
}
```

El `Style` de un documento es un `MarkdownTheme`, el record que guarda el slot `Markdown` del tema
(ver [DesignSystem](DesignSystem-es#slots-del-tema)): lo que nombra gana, miembro a miembro, y lo
que deja nulo es del tema, luego el valor por defecto. Así un tema da estilo a todos los documentos
a la vez, y un documento todavía puede decir otra cosa.

## Qué baja a qué

| Markdown | Componente |
| --- | --- |
| Encabezado 1 a 4 | `Text` en los peldaños de `TypeRole` (`Heading`, `Title`, `TitleSmall`, `Label`) |
| Párrafo | UN `Text` con spans `TextRun`: negrita, *cursiva*, código en línea, enlaces dentro de la frase |
| `código en línea` | un span mono un paso por debajo del tamaño de la prosa, conservando la caja de línea del párrafo |
| `[enlace](href)` | `TextRun.Destination`, que navega en LOS DOS destinos (Photon hace hit-test del run desde la 0.2.0-preview.28). Un destino cuyo esquema no es `http`, `https`, `mailto` o `tel` no lleva a ninguna parte en la web (ver Components, Qué destinos lleva un enlace) |
| Código con cerca | `CodeBlock`, resaltado por las mismas reglas que usa el CodeEditor, con su botón de copiar |
| cerca ` ```mermaid ` | un diagrama [Mermaid](Mermaid-es), dibujado de forma nativa por el design system |
| Lista (`-`, `1.`) | gutter de marcador + párrafos con spans, un peldaño de anidamiento |
| `> cita` | una caja con borde al inicio |
| Tabla | filas de `Grid` bajo una tarjeta con marco de línea fina |
| `---` | `Divider` |

Un párrafo es un `Text` con spans, nunca una fila de Texts, porque una fila rompe entre runs en lugar
de entre palabras, así que una frase con tres fragmentos de código envolvería en los fragmentos.

### El énfasis se dibuja en todos los destinos

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="bool Italic" src="src/eQuantic.UI.Primitives" -->

`*cursiva*` ahora se inclina: `TypeStyle` ganó el eje (compone con el peso y con mono, así que
`**negrita *cursiva***` y el código en cursiva existen los dos), y la valla que esta página llevaba
("la cursiva se parsea pero se pinta recta") se cerró con él, un bucle en el componente después,
exactamente como prometía. En Photon la misma versión hizo que el párrafo entero se dibujara RUN POR
RUN, así que la palabra en negrita, el fragmento de código en línea y el enlace a mitad de frase
dejaron de disolverse en prosa plana ahí. Vea [Photon](Photon-es) para la mecánica de los fragmentos.

## Un parser, todos los lados

El parser (`MarkdownParser.Parse` / `.Inline`, público, porque el modelo de bloques es usable sin el
componente) está escrito en el subconjunto de eqc y corre en **cada lado del framework**: el mismo C#
parsea durante el SSR y en Photon, y su gemelo transpilado parsea en el navegador. Eso es lo que hace
que el render del servidor y el re-render del cliente coincidan por construcción, y lo que permite que
un mensaje de chat que entra como stream al estado del cliente se re-renderice con **cero idas y
vueltas al servidor**.

La paridad no se aspira, se fija: un documento canónico y un volcador de formas viven en las dos
suites de pruebas (`MarkdownParserTests.cs`, `markdown-parser.spec.ts`) con literales esperados
idénticos. Si el gemelo llegara a discrepar del parser de C#, una suite se rompe antes que una
página.

El diseño del escáner (los fragmentos de código reclaman sus caracteres primero, un solo recorrido de
izquierda a derecha, sin regex) viene del sitio de documentación que lo probó en producción; el sitio
conserva su propio dialecto (los callouts a partir de citas encabezadas en negrita, las marcas de
versión `eq:`) como transformaciones sobre estos bloques.

## Vallas (v1, deliberadas)

- **El énfasis es solo con asterisco**: `_los guiones bajos_` se quedan literales; la prosa sobre
  código está llena de `identificadores_con_guiones_bajos`.
- **Las imágenes se leen como su texto alt enlazando a la fuente**: la caja de un nodo `Image` se
  conoce antes de leer el archivo, y una dirección de markdown solo se conoce al ejecutar y no declara tamaño.
- **El HTML en crudo nunca pasa**: una superficie de inyección en la web, sin sentido en Photon.
- **Solo código con cerca**: no hay bloques con indentación de cuatro espacios; los callouts de
  alerta de GitHub (`> [!NOTE]`) son por ahora un dialecto a nivel de aplicación. Una cerca
  ` ```mermaid ` es la excepción que sí se renderiza: vea [Mermaid](Mermaid-es).
