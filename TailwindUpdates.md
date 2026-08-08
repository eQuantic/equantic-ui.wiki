# Tailwind Integration

Tailwind CSS support lives in the `eQuantic.UI.Tailwind` package. Its job is **build-time CSS
generation**: the embedded Bun runs the Tailwind CLI during `dotnet build` — zero Node.js, zero
npm, zero manual targets — and the extensions wire the generated stylesheet into the HTML shell.

Component styling itself is the write-once theme's job (`UseTheme` — see
[DesignSystem](DesignSystem)); Tailwind is the utility-CSS path for app-authored markup such as
`DynamicElement` escapes and `ClassName` on the low-level HTML layer.

**Full documentation lives on the [Styling](Styling) page** — setup, `UseTailwind()`,
dark mode, and the compile-time `TW` helpers.
