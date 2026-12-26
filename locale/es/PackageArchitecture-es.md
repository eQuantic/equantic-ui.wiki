# Arquitectura de paquetes

> 🌐 Esta página en: [English](PackageArchitecture) · [Português](PackageArchitecture-pt-BR) · **Español** · [Français](PackageArchitecture-fr) · [Deutsch](PackageArchitecture-de)

Este documento explica la arquitectura de paquetes de eQuantic.UI y los principios detrás de su diseño autocontenido.

## Principio central: paquetes autocontenidos

Cada paquete de eQuantic.UI es **autocontenido** y gestiona sus propios artefactos. El SDK actúa como un orquestador que referencia a los demás paquetes mediante las propiedades que NuGet genera por sí mismo.

### La razón del diseño

**El antipatrón que el diseño rechaza, el SDK incrustando artefactos de otros paquetes:**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (copiado de Server)
└─ tools/StandardComponents/*.cs (copiado de Components)
```

**Por qué esa forma falla:**

- **Acoplamiento fuerte**: el SDK tiene conocimiento directo de las tripas de Server y Components
- **Conflictos de versión**: el consumidor restaura una versión de Server y el SDK lleva una copia de otra
- **Duplicación de artefactos**: los mismos archivos existen en varios paquetes
- **Inflexible**: no se puede actualizar Server ni Components sin republicar el SDK

### La arquitectura: paquetes autocontenidos

```
eQuantic.UI.Server.nupkg ✅
├─ lib/net10.0/eQuantic.UI.Server.dll (incrusta el runtime que sirve en /_equantic/runtime/<set hash>/runtime.js)
└─ tools/runtime/runtime.js (los mismos bytes, para que el SDK los copie)

eQuantic.UI.Components.nupkg ✅
└─ tools/strings/*.resx (los textos que dicen los componentes)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (incluye solo Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server,
│                   el paquete de bun de la plataforma y el analizador Generators)
├─ Sdk/Sdk.targets (resuelve los artefactos de los demás paquetes vía propiedades $(Pkg*))
├─ tools/net10.0/  (eqc y eqicon, las dos herramientas de build que el SDK ejecuta)
└─ tools/netstandard2.0/  (las tareas que las arrancan, y todo otro programa, sin shell)
```

**Beneficios:**

- ✅ **Desacoplamiento**: cada paquete es dueño de sus artefactos y los gestiona
- ✅ **Versionado correcto**: siempre se usa la versión instalada por el consumidor
- ✅ **Sin duplicación**: una única fuente de verdad por artefacto
- ✅ **Evolución independiente**: los paquetes se pueden actualizar por separado
- ✅ **Interfaz clara**: el SDK usa propiedades de NuGet bien definidas

## Responsabilidades de cada paquete

No existe un paquete `eQuantic.UI.Core`: cada parte vive en el ensamblado que es su dueño. La
superficie del DOM está en **Web**, los atributos de contrato en **Primitives**, los metadatos y los
assets en **Server**, el estado de optimización de imágenes en **Images**, y `[Page]` y
`[ServerAction]` vienen con el namespace que la página ya importa para el vocabulario.

### eQuantic.UI.Primitives

**Propósito**: el vocabulario abstracto y los contratos

**Contiene:**

- El vocabulario visual contra el que se escribe un componente: nodos, layout, estilos tipados, tokens, tema
- Las bases de componente, `StatelessComponent` y `StatefulComponent`
- Los atributos de contrato: `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]`, `[FormModel]`, `[UiFactory]`

**Empaqueta:** solo la DLL compilada (sin artefactos adicionales). Cero dependencias.

### eQuantic.UI.Web

**Propósito**: el realizador web, y la vía de escape al DOM

**Contiene:**

- El realizador que baja los componentes compartidos a DOM y CSS atómico
- La vía de escape: `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder`

**Empaqueta:** solo la DLL compilada (sin artefactos adicionales)

### eQuantic.UI.Components

**Propósito**: la biblioteca de componentes write-once (Button, Input, Card, etc.), escrita contra Primitives y realizada por destino

**Contiene:**

- La DLL compilada para el uso en ejecución
- Los **textos de la propia biblioteca** (`tools/strings/SdkResources*.resx`), lo que sus componentes muestran y anuncian, en cada cultura que el SDK entrega

**Empaquetado:**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

**¿Por qué textos, y ninguna fuente?**

La compilación de una aplicación escribe los catálogos de cultura que el navegador lee, y los textos de la biblioteca
entran en ellos enteros: quien los lee está en el conjunto del runtime, hecho por otra compilación, así que ninguna
página de la aplicación dice cuáles necesita. El resto de la biblioteca llega a la compilación sin su fuente. El
compilador (`eqc.dll`) lee las definiciones de los componentes en el ensamblado que la aplicación referencia, como csc,
y el JavaScript de la biblioteca NO se compila por
aplicación: los módulos transpilados son módulos del conjunto del runtime, junto al núcleo `runtime.js`, y eqc
encamina los imports de `using eQuantic.UI.Components` a la entrada del conjunto que tiene cada uno.

**Uso desde el SDK:**

```xml
<!-- Sdk/Sdk.targets, target EqCompile -->
<_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

<!-- Entregado al compilador en un archivo de respuesta, un argumento por línea, con los
     ensamblados exactos contra los que compila csc (refs). eqc se arranca con RunProgram, el
     compilador y ese archivo como lista de argumentos, así que ningún shell lee una ruta ni un
     nombre en el camino -->
<RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
```

### eQuantic.UI.Runtime

**Propósito**: el TypeScript del runtime del navegador (DOM virtual, reconciliador, gestión de estado) y su prueba

**Empaqueta:** nada. El proyecto no se empaqueta (`IsPackable=false`): el bundle que ejecuta una
aplicación lo escribe `eQuantic.UI.Server` desde `boot.ts`, que importa este TypeScript, y ese
paquete es el que lo lleva (más abajo). Lo que el proyecto ejecuta es la prueba del runtime, a través
del bun embebido: `dotnet build src/eQuantic.UI.Runtime -t:TestRuntime` instala las dependencias de
`bun.lock` tal como están fijadas, verifica tipos con `tsc` y corre vitest una vez.

### eQuantic.UI.Runtime.{Os}{Arch}

**Propósito**: el Bun embebido, un paquete por SO y arquitectura: `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Contiene:**

- El ejecutable de Bun, comprimido (`tools/bun/bun-darwin.zip`, `bun-linux.zip` o `bun.exe.zip`); el SDK lo descomprime en la caché del usuario, nunca en la carpeta del paquete, así que la caché de paquetes puede ser de solo lectura
- Nada más. Los paquetes no declaran dependencias

**¿Por qué paquetes separados?**

- `Sdk.props` referencia exactamente UNO de ellos, elegido por `[MSBuild]::IsOSPlatform` y la `OSArchitecture` de la máquina, así que un consumidor descarga un binario, nunca seis
- Separación limpia entre la lógica de runtime y las herramientas de build
- La versión y el SHA-256 de cada zip están fijados en `bun-toolchain.json` y comprobados por los tests. Vea [Flujo de build](BuildFlow-es)

### eQuantic.UI.Server

**Propósito**: la integración con ASP.NET Core

**Contiene:**

- El renderizado en servidor (SSR)
- El sistema RPC de Server Actions
- Middleware y routing
- Metadatos (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) y assets (`IRequireAssets`, `AssetBuilder`)
- El runtime.js embebido, servido en `/_equantic/runtime/<set hash>/runtime.js`
- `tools/runtime/runtime.js`: los mismos bytes como archivo, para que el SDK lo copie junto a los módulos de una aplicación

**Nota:** el Server es el único escritor del runtime. Su target `BundleRuntime` empaqueta `boot.ts`
en `wwwroot/runtime.js` antes de cada build; el compilador incrusta ese archivo como
**EmbeddedResource**, que es lo que responde `/_equantic/runtime/<set hash>/runtime.js`, y el target de empaquetado
`CollectServedRuntime` pone el mismo archivo en `tools/runtime/runtime.js`. La copia que el build del
consumidor usa es ese archivo, byte por byte.

### eQuantic.UI.Generators

**Propósito**: el generador de código que escribe la superficie declarativa de factories para los componentes de la PROPIA aplicación

**Contiene:**

- Solo los generadores y sus analizadores: las factories, los formularios, los valores que una página hidrata, la política de contenido que lee el build y las comprobaciones `EQ3106` a `EQ3108`. `Sdk.props` los entrega como analizador (`PrivateAssets="all"`), así que son una dependencia de tiempo de build y nada de ellos se entrega con la aplicación
- Una app de Photon recibe las factories, los formularios y las mismas comprobaciones de `eQuantic.UI.Native.Generators`, compilados de los mismos archivos, así que ningún SDK trae un segundo ensamblado
- Las factories se dejan fuera con `<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`. Vea [Superficie declarativa](DeclarativeSurface-es)

### eQuantic.UI.Sdk

**Propósito**: el orquestador del SDK de MSBuild

**Contiene:**

- `Sdk.props` - incluye por sí mismo Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server, el paquete de bun de la plataforma y el analizador Generators
- `Sdk.targets` - los targets de MSBuild para la compilación, la copia de runtime.js, el catálogo de vectores y el icono de la aplicación web
- `tools/net10.0/eqc.dll` - el ejecutable del compilador (proyecto `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - la herramienta de iconos (proyecto `eQuantic.UI.Native.Build`): `Assets/**/*.svg` → `Vectors.g.cs`, y el icono de la aplicación → `wwwroot/_equantic/icons`
- `tools/netstandard2.0/eQuantic.UI.Sdk.Tasks.dll` - las tareas de MSBuild con las que el SDK arranca cada programa (proyecto `eQuantic.UI.Sdk.Tasks`): `RunProgram`, un programa y una lista de argumentos sin shell, y `LinkDirectory`, el enlace a `node_modules` que necesita un `BunPackage`. netstandard2.0 es lo que carga cualquier MSBuild, el del SDK de .NET y el de Visual Studio (*Desde 0.2.0-preview.62*)

Las dos herramientas y las tareas llegan a `tools/` como **aristas del propio grafo de build del
proyecto del SDK**: ítems `ProjectReference` con `ReferenceOutputAssembly="false"` y
`PrivateAssets="All"`, cuya salida recoge el target de empaquetado `CollectBuildOutput`. Nada enlaza
contra ellas y el paquete no gana ninguna dependencia.

**NO contiene:**

- ❌ Artefactos de runtime (referencia al paquete Server)
- ❌ Textos de los componentes (referencia al paquete Components)

**Responsabilidades:**

1. **Gestión de paquetes**: incluye por sí mismo los paquetes necesarios vía `Sdk.props`
2. **Orquestación del build**: coordina la compilación, el empaquetado y la generación de assets
3. **Resolución de artefactos**: resuelve runtime.js y las fuentes de los componentes desde sus paquetes
4. **Herramientas**: provee el compilador (`eqc.dll`) y la herramienta de iconos (`eqicon.dll`)

### eQuantic.UI.Sdk.Native

**Propósito**: el mismo SDK para dispositivos (macOS, iOS, Android). Vea [Photon](Photon-es)

Responde a las dos preguntas de arriba igual: los paquetes hermanos se resuelven a la versión del
propio SDK, y la herramienta que ejecuta (`eqicon`, para el icono de la aplicación, el bundle, el
manifest de capacidades y los catálogos de vectores y de fuentes) es o lo que el árbol de código acaba de construir o lo que el paquete
entregó bajo `tools/net10.0/`.

### Una biblioteca de fuentes: un paquete de C# write-once

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

**Propósito**: un paquete opcional cuyo C# se compila CON cada app, de modo que una app que no lo referencia no paga
nada por él. [`eQuantic.UI.Sheet.Formulas`](Formulas-es) es el primero; cualquier autor de paquetes puede escribir otro.

**Contiene:**

- Los archivos `.cs` del paquete en `tools/source`
- Un `EqSourceLibrary.marker` en la raíz de `tools/source`. Es la declaración del propio paquete de que su C# llega al
  navegador, y el pack escribe en él lo que compiló el compilador del paquete: las `DefineConstants` del proyecto y sus
  elementos Compile, una ruta por línea, y los archivos que generó el build. Un archivo enlazado desde fuera del
  proyecto se empaqueta en `linked/`
- El ensamblado en `lib/`, una referencia .NET corriente para Photon y para el servidor

Un proyecto se declara teniendo un `EqSourceLibrary.marker` propio junto a su archivo de proyecto, y `dotnet pack` hace
el resto; no se añade ninguna propiedad de MSBuild.

**Cómo lo entrega el SDK a eqc:** `Sdk.targets` encuentra el marker junto a un ensamblado referenciado como encuentra el de
un paquete de iconos (`<paquete>/lib/<tfm>/X.dll` hasta `<paquete>/tools/source`) y pone el paquete en la lista de
proyectos referenciados que entrega a eqc, con los fuentes que el marker nombra. eqc lo compila entonces como compila un
proyecto que la app referencia: solo lo que las páginas alcanzan se vuelve módulo del bundle de la app, cada uno con el
ámbito de C# y las constantes del propio paquete, y un tipo alcanzado que no puede cruzar se informa donde se declara.
Junto a un árbol de fuentes, una `ProjectReference` a un proyecto del SDK cuyo directorio guarda el marker se mantiene en
esa lista, donde todo otro proyecto del SDK es del runtime. eqc rechaza un marker que nombra un archivo fuera del paquete.

**Qué decide "el runtime lo provee":** el ensamblado del propio tipo, antes de su namespace. `eQuantic.UI.Sheet.Formulas`
empieza como el `eQuantic.UI.Sheet` del motor, y solo el namespace habría importado sus tipos de un `runtime.js` que no
los tiene.

**NO cambia:** el `runtime.js` servido, byte a byte, con el paquete y sin él; y una app que no referencia el paquete no
tiene ninguno de sus módulos.

#### El paquete de un lenguaje de diseño

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

[`eQuantic.UI.Material`](DesignSystem-es#los-records-propios-de-un-tema) lleva sus fuentes del mismo modo, con un `EqSourceLibrary.marker` junto a su archivo de proyecto, así que una página que lee sus records (`context.Theme.Value<MaterialColorRoles>()`) o construye su tema (`MaterialTheme.FromSeed(seed)`) recibe el gemelo exacto de lo que alcanza. La lectura de un record de un paquete que no lleva fuentes es un error de build que nombra el paquete (EQ2020). **Todavía no para un paquete escrito fuera de este repositorio:** el paso que escribe el marker y empaqueta las fuentes es de este repositorio, así que `dotnet pack` no lo hace por el paquete de otro autor hasta que el paso de empaquetado llegue a todo proyecto que referencia el vocabulario (#2551).

### eQuantic.UI.Lucide / Heroicons / ...

**Propósito**: catálogos de iconos

**Contiene:**

- Un `IconGlyph` generado por icono, como propiedad para que el trimmer pueda descartar los que nadie nombra: datos write-once, usados igual en web y en nativo
- Un `EqIconPack.marker` en la raíz de las fuentes. El SDK descubre un pack referenciado por ese marcador y entrega sus fuentes a eqc como fuentes de referencia, así que un glifo se inlinea en el sitio de uso y no se entrega ningún módulo JavaScript por pack
- Ninguna llamada de registro: referenciar el paquete es toda la configuración. Vea [Iconos](Icons-es)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Propósito**: componentes de gráficos especializados

**Contiene:**

- Envoltorios de gráficos
- Declaraciones de assets vía `IRequireAssets`
- **API fluida**: se registra solo mediante las extensiones `UseChartJs()` / `UseApexCharts()` sobre `UIOptions`.

### eQuantic.UI.Design

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

**Propósito**: El motor de diseño, para un editor o un servidor. Nunca es dependencia de una app: ninguno de los SDK lo referencia.

**Contiene:**

- La sesión que compila el buffer en edición contra el proyecto real, y las operaciones del protocolo de diseño, compuestas con `services.AddDesignEngine()`
- `tools/eqphoton/`: el renderizador Photon que el motor inicia en cada fotograma nativo, que `buildTransitive/eQuantic.UI.Design.targets` copia a `eqphoton/` junto a la salida del proyecto que lo consume
- **Clase de superficie `tool`**: su API sirve a las herramientas del SDK y queda fuera de la promesa de compatibilidad, como la de `eQuantic.UI.Compiler`

## Propiedades de paquete de NuGet

NuGet genera una propiedad `$(Pkg*)` para un paquete instalado SOLO cuando su `PackageReference`
lleva `GeneratePathProperty="true"`. `Sdk.props` lo pone exactamente en los paquetes cuyo CONTENIDO
leen los targets, a saber Components, Charts, Spreadsheets, Server y el paquete de bun de la plataforma:

```xml
<!-- Autogenerado en obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Charts>/Users/name/.nuget/packages/equantic.ui.charts/<version></PkgeQuantic_UI_Charts>
  <PkgeQuantic_UI_Spreadsheets>/Users/name/.nuget/packages/equantic.ui.spreadsheets/<version></PkgeQuantic_UI_Spreadsheets>
  <PkgeQuantic_UI_Server>/Users/name/.nuget/packages/equantic.ui.server/<version></PkgeQuantic_UI_Server>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**El SDK las usa para resolver artefactos:**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>
  </PropertyGroup>
  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="..." />
</Target>
```

**Beneficios:**

- ✅ El SDK no necesita conocer los detalles de la estructura del paquete
- ✅ Funciona con cualquier versión de paquete que instale el consumidor
- ✅ Resolución automática de la caché por NuGet
- ✅ Ninguna ruta escrita a mano

## Gestión de versiones

### Una versión

Cada paquete se versiona desde UNA línea en el `Directory.Build.props` del repositorio, y una
etiqueta de release los publica todos en esa versión. El número actual no se cita aquí a propósito:
cambia en cada release, y un número viejo en la documentación es como se engaña a quien lee. Lea el
archivo.

### El SDK fija a sus hermanos en su propia versión

`Sdk.props` lee la versión del nuspec del propio paquete del SDK instalado y pide cada hermano a esa
versión. La alternativa es un comodín, así que un build junto al árbol de código, que no tiene nuspec,
nunca falla por falta de un número:

```xml
<!-- Sdk/Sdk.props -->
<PropertyGroup Condition="Exists('$(_EqSdkNuspecPath)')">
  <_EqSdkVersion>$([System.Text.RegularExpressions.Regex]::Match($([System.IO.File]::ReadAllText('$(_EqSdkNuspecPath)')),
      '&lt;version&gt;(.+?)&lt;/version&gt;').Groups[1].Value)</_EqSdkVersion>
</PropertyGroup>
<PropertyGroup Condition="'$(_EqSdkVersion)' != ''">
  <_EqVersion>$(_EqSdkVersion)</_EqVersion>
</PropertyGroup>
<PropertyGroup Condition="'$(_EqVersion)' == ''">
  <_EqVersion>*</_EqVersion>
</PropertyGroup>

<ItemGroup Condition="'$(_EqSourceTree)' != 'true'">
  <!-- IsImplicitlyDefined: Central Package Management takes these versions, and an id an app writes again keeps
       this item (and its GeneratePathProperty) instead of losing it to the app's. -->
  <PackageReference Include="eQuantic.UI.Primitives" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Code" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Sheet" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Components" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Charts" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Spreadsheets" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Web" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <!-- El Server lleva el runtime que sirve también como archivo (tools/runtime/runtime.js). -->
  <PackageReference Include="eQuantic.UI.Server" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <!-- más el ÚNICO paquete eQuantic.UI.Runtime.{Os}{Arch} para esta máquina -->
</ItemGroup>
```

Así el consumidor declara la versión UNA vez, en la entrada `msbuild-sdks` de `global.json` que la
plantilla estampa, y los hermanos la siguen. El SDK nativo hace lo mismo con la alternativa `*-*`, para
que un SDK preview pueda restaurar sus propios hermanos preview.

#### Un paquete opcional también toma la versión del SDK

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="_EqApplyImplicitVersions" src="src/eQuantic.UI.Sdk" -->

Una app referencia un paquete opcional solo por su id, `<PackageReference Include="eQuantic.UI.Lucide" />`,
y el SDK le da su propia versión, como a sus propias referencias: un target del SDK, ejecutado antes de
recoger los paquetes para un restore, rellena toda referencia `eQuantic.UI` sin versión y, bajo Central
Package Management, añade el `PackageVersion` que la app no listó. `_EqVersion` es del propio SDK y ya no
es algo que una app defina: un proyecto que aún define `EQuanticUIVersion` se encuentra con
[EQ4011](Diagnostics-es). Junto al árbol de código fuente del repositorio no hay paquete ni versión, así
que una referencia sin versión a un paquete `eQuantic.UI` allí falla con [EQ4012](Diagnostics-es), que
manda escribir la referencia al proyecto, como hacen los samples.

#### Una segunda versión hace fallar el build

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticRequireOneVersion" src="src/eQuantic.UI.Sdk" -->

Una referencia que escribe una versión de un paquete `eQuantic.UI` distinta de la del propio SDK (un
`Version`, un `VersionOverride` o un `PackageVersion` central) falla con [EQ4010](Diagnostics-es),
nombrando el paquete, su versión y la del SDK, antes de que un restore recoja los paquetes: paquetes de
una versión bajo un SDK de otra compilarían y luego fallarían de formas que no nombran ninguna de las
dos. La misma versión se acepta, porque es redundante. Un proyecto que fija las dos quita la versión de
sus referencias y cambia solo `global.json`.

## Escenario de desarrollo frente al de consumo

### Escenario de consumo (paquetes de NuGet)

```
MiApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:  { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props: no hay árbol de código al lado → PackageReferences a $(_EqVersion)
  ↓ NuGet instala los paquetes en la caché
~/.nuget/packages/equantic.ui.server/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ NuGet genera las propiedades $(Pkg*)
obj/MiApp.csproj.nuget.g.props
  ↓ el SDK resuelve los artefactos
Sdk.targets usa $(PkgeQuantic_UI_Server)/tools/runtime/runtime.js
  ↓ y ejecuta las herramientas que entregó
<paquete del Sdk>/tools/net10.0/eqc.dll, eqicon.dll
```

### Escenario de desarrollo (árbol de código)

Un build desde el propio árbol del repositorio (los ejemplos, el sitio, un scaffold bajo prueba) no
pasa por NINGÚN paquete. Los mismos `Sdk.props` y `Sdk.targets` detectan el árbol a su lado y cambian
a referencias de proyecto; no hay feed local, ni caché que limpiar, ni paso de empaquetado entre una
edición y su efecto. `dotnet build samples/DefaultUIDashboard` es todo el ciclo.

Un ejemplo importa los dos archivos del SDK directamente:

```xml
<!-- samples/DefaultUIDashboard/DefaultUIDashboard.csproj -->
<Project>
    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.props" />

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <!-- Los packs de iconos son OPT-IN: referencia los conjuntos que uses. -->
    <ItemGroup>
        <ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />
    </ItemGroup>

    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.targets" />
</Project>
```

`Sdk.props` decide entre paquetes y proyectos con UNA propiedad, y en modo de desarrollo declara
además las dos herramientas de build como aristas del grafo de build:

```xml
<!-- Sdk/Sdk.props -->
<_EqSourceTree Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</_EqSourceTree>

<ItemGroup Condition="'$(_EqSourceTree)' == 'true'">
  <!-- Las HERRAMIENTAS de build que este proyecto ejecuta, como aristas del grafo: nada enlaza
       contra ellas, solo tienen que EXISTIR antes de que corran nuestros targets, que es
       exactamente lo que garantiza una arista. -->
  <ProjectReference Include="$(_DevRootDir)eQuantic.Build\eQuantic.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Native.Build\eQuantic.UI.Native.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Primitives\eQuantic.UI.Primitives.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Code\eQuantic.UI.Code.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Sheet\eQuantic.UI.Sheet.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Components\eQuantic.UI.Components.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Charts\eQuantic.UI.Charts.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Spreadsheets\eQuantic.UI.Spreadsheets.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Web\eQuantic.UI.Web.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Server\eQuantic.UI.Server.csproj" />
  <!-- más el ÚNICO proyecto eQuantic.UI.Runtime.{Os}{Arch}, y eQuantic.UI.Generators como analizador -->
</ItemGroup>
```

Por qué aristas y no una tarea `<MSBuild>` en línea: un build en línea ejecuta una SEGUNDA
instancia de cada proyecto de herramienta bajo sus propias propiedades globales, compitiendo con el
build de la solución por el mismo `bin/`, y un target que ejecuta la herramienta tras
`Exists(eqicon.dll)` lee "no" en un build en frío y "sí" en el segundo, así que pasa o falla por el
accidente de dónde están los proyectos en el `.sln`. Una arista la ordena y serializa
MSBuild mismo. `Private="false"` mantiene el apphost y el json de un exe fuera del `bin/` de la
aplicación; `GlobalPropertiesToRemove` evita que una cabecera de dispositivo entregue a una
herramienta de `net10.0` plano su framework o su identificador de runtime.

`Sdk.targets` lee entonces el mismo `_EqSourceTree`, definido una vez en `Sdk.props`, para decidir dónde
están las dos herramientas, y de dónde vienen los artefactos cuando no hay ninguna propiedad
`$(Pkg*)` puesta:

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>

<!-- Un árbol de código ejecuta lo que sus aristas acaban de construir; un paquete ejecuta lo que
     entregó bajo tools/. Un EqcCliPath que declare el proyecto gana a los dos. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artefactos: primero el $(Pkg*) del paquete, el árbol junto al SDK en caso contrario -->
<_EqcLibraryStringsDir Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

Una herramienta que falte de todos modos falla por su nombre antes de que corra nada: `EQ4002` para
eqc, `EQ4001` para eqicon: un grafo roto en un árbol de código, un paquete roto venido de NuGet, una
ruta equivocada bajo un `EqcCliPath` explícito. Ninguno de ellos se arregla construyendo dos veces.
Vea [Diagnósticos](Diagnostics-es).

El directorio `artifacts/packages` que el `nuget.config` del repositorio todavía declara como fuente
local NO es parte de este flujo: nada en un build desde el árbol de código escribe en él ni lo lee.
Para validar un cambio por el camino REAL del consumidor (paquetes, `global.json`, restore), use la
receta de feed local en [Flujo de build](BuildFlow-es#consumir-un-sdk-no-publicado-desde-paquetes-locales).

**Beneficios:**

- Quien desarrolla el framework trabaja directamente con el código; una edición es visible en el siguiente `dotnet build`
- Ningún pack, ningún restore, ningún paso de caché entre una edición y el ejemplo que la muestra
- Los mismos `Sdk.props` y `Sdk.targets` funcionan en los dos escenarios: el camino del consumidor nunca es otro código, solo otra respuesta a "¿hay un árbol a mi lado?"

## Buenas prácticas

### ✅ Haz

1. **Deja que cada paquete gestione sus propios artefactos**
   - Server empaqueta el runtime.js que sirve
   - Components empaqueta los textos que dicen sus componentes

2. **Referencia vía propiedades de NuGet**
   - Usa `$(PkgeQuantic_UI_*)` en lugar de rutas escritas a mano

3. **Provee alternativas para el desarrollo**
   - Permite que el SDK encuentre los artefactos en el árbol de código cuando se desarrolla el framework

4. **Falla por el nombre**
   - Una herramienta o un artefacto que falta es un error que dice qué paquete o qué arista falta, nunca una advertencia y un build que sigue sin JavaScript

### ❌ No hagas

1. **No incrustes artefactos de otros paquetes**
   - El SDK NO debería copiar el runtime.js del Server dentro de sí

2. **No uses rutas relativas entre paquetes**
   - Mal: `$(MSBuildThisFileDirectory)../../../Server/tools/runtime/`
   - Bien: `$(PkgeQuantic_UI_Server)/tools/runtime/`

3. **No dejes una herramienta junto al SDK a mano**
   - Una copia que dejó un build anterior está vieja por construcción; el SDK ejecuta lo que sus aristas acaban de construir, o lo que entregó el paquete

4. **No crees dependencias circulares**
   - Los paquetes deben tener un grafo de dependencias claro

## Resolución de problemas

### No se encuentra runtime.js

```
Error: eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version …) at tools/runtime/runtime.js; try 'dotnet restore --force'.
```

**Causa:** `$(PkgeQuantic_UI_Server)` está vacía, y no hay un árbol de código junto al SDK cuyo
proyecto Server haya escrito `wwwroot/runtime.js` (ese archivo es la salida del build del Server)

**Arreglo:**

```bash
dotnet restore --force
# Comprueba que el paquete Server lleva el runtime
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/
```

### No se encuentran los textos de la biblioteca de componentes

```
Error: eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version …) at tools/strings/; try 'dotnet restore --force'.
```

**Causa:** `$(PkgeQuantic_UI_Components)` está vacía y no hay un árbol de código junto al SDK

**Arreglo:**

```bash
dotnet restore --force
# Verifica que el paquete Components tiene los textos
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/strings/
```

### EQ4002 / EQ4001: falta una herramienta de build

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Causa:** en un árbol de código, el proyecto de la herramienta no se construyó antes que este (un
grafo de build roto, lea los errores ARRIBA de este); desde un paquete, el paquete salió sin
`tools/net10.0/`; con un `EqcCliPath` explícito, la ruta nombra un archivo que no está ahí

**Arreglo:** ninguno de ellos se arregla construyendo dos veces. Arregle el grafo, limpie los
paquetes de eQuantic de la caché y restaure de nuevo, o arregle la ruta. Vea
[Diagnósticos](Diagnostics-es)

### Se usa la versión equivocada

**Síntoma:** el build usa un runtime.js viejo a pesar de un paquete Server nuevo

**Causa:** la caché de NuGet no se limpió

**Arreglo:**

```bash
# Limpia ese paquete concreto de la caché
rm -rf ~/.nuget/packages/equantic.ui.server/<version>

# Fuerza el restore
dotnet restore --force --no-cache
```

Desde el checkout del framework, `dotnet msbuild -t:EqClearCache` quita de la caché todos los
paquetes `equantic.*` de una vez.

## Documentación relacionada

- [Flujo de build](BuildFlow-es) - la pipeline de build completa, y la receta del feed local
- [Runtime](Runtime-es) - la arquitectura del runtime y su distribución
- [Compilador](Compiler-es) - cómo funciona el compilador de C# a JS
- [Diagnósticos](Diagnostics-es) - cada EQxxxx que reportan el SDK y el compilador


## El runtime es un conjunto de módulos (*Since 0.3.0-preview.1*)

`runtime.js` es el núcleo, no el runtime entero. El `BundleRuntime` del Server ejecuta `eqc runtime-set`, que construye el núcleo, el
runtime de desarrollo (`runtime.dev.js`) y los módulos que el núcleo no lleva (toda la biblioteca de componentes, los tres motores detrás de ella y las clases de nodo cuyo lowering está diferido) en UN build de bun con `--splitting`: lo que dos de ellos comparten es un chunk propio, y un módulo tiene una copia y
un estado. Escribe el conjunto en `wwwroot/runtime/` y el `runtime.modules.json` a partir de lo que el bundler exportó: para cada nombre,
el módulo que lo exporta, y el hash del conjunto.

El núcleo es lo que `boot.ts` alcanza por import estático, y la biblioteca no tiene barril: una página descarga el módulo de un componente, y lo que solo ese componente usa, cuando su grafo de módulos alcanza el componente, y nunca en otro caso.

- eqc lee ese manifiesto (`--runtime-modules`, entregado por `Sdk.targets`): un nombre que el núcleo exporta se importa de `@equantic/runtime`,
  uno que exporta una entrada, de `@equantic/runtime/<Entrada>`, y un tipo que el manifiesto no tiene es el error de build `EQ0003`.
- El Server sirve el conjunto en `/_equantic/runtime/<hash del conjunto>/`, inmutable y comprimido, y el import map de la página nombra el núcleo
  y el prefijo: `"@equantic/runtime": "/_equantic/runtime/<hash>/runtime.js"` y `"@equantic/runtime/": "/_equantic/runtime/<hash>/"`. El hash
  sale de los archivos del conjunto y cambia con el SDK, nunca con el build de la app, así que un módulo tiene una sola URL durante la vida de
  un documento, un hot reload incluido.
- El paquete lleva el conjunto en `tools/runtime/`, y `EqCopyRuntime` copia esa carpeta a `wwwroot/_equantic/runtime/`.
- El documento precarga el grafo de su página. eqc escribe `wwwroot/_equantic/modules.graph.json` junto al bundle: para cada página y
  para el layout, los módulos de la app que alcanza por import estático y los módulos del conjunto detrás de ellos, leídos de los grafos
  de los propios bundlers. El servidor escribe un `<link rel="modulepreload">` por módulo de la clausura del núcleo (la del runtime de
  desarrollo donde corre el ciclo de desarrollo) y del grafo de la página y del layout, con el nonce de la página, después del import map.
  Cada uno nombra la URL con la que la página luego importa el módulo, así que el navegador pide el grafo entero de una vez, y cada módulo
  una sola vez, en lugar de descubrirlo un import a la vez. La app no escribe nada.
