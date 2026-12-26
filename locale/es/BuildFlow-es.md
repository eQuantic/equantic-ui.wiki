# Flujo de compilación de eQuantic.UI

> 🌐 Esta página en: [English](BuildFlow) · [Português](BuildFlow-pt-BR) · **Español** · [Français](BuildFlow-fr) · [Deutsch](BuildFlow-de)

Este documento describe el flujo de compilación de eQuantic.UI, demostrando cómo el framework mantiene **cero dependencias externas** para el consumidor.

## Flujo visual

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DESARROLLO (árbol de código)                         │
└─────────────────────────────────────────────────────────────────────────────┘

  src/eQuantic.UI.Runtime/src/**/*.ts          src/eQuantic.UI.Sdk/Resources/boot.ts
         │                                              │
         └──────────────────┬───────────────────────────┘
                            ▼
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │  (eQuantic.UI.Server)            │
  │                                  │
  │  target ResolveBunForServer:     │
  │  └─ el bun incrustado del        │
  │     proyecto Runtime.{Os}{Arch}  │
  │     (extraído del .zip, +x)      │
  │                                  │
  │  target BundleRuntime, antes de  │
  │  cada compilación:               │
  │  └─ "$(_BunPath)" build boot.ts  │
  │     --outfile wwwroot/runtime.js │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/runtime.js  ──── el ÚNICO bundle: incrustado en Server.dll y servido en
         │                 /_equantic/runtime/<set hash>/runtime.js, y el archivo que una compilación
         │                 desde el árbol copia al lado de los módulos de una app
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (todo proyecto empaquetable)    │
  │                                  │
  │  Server: CollectServedRuntime    │
  │  └─ wwwroot/runtime.js →         │
  │     tools/runtime/runtime.js     │
  │  Sdk: CollectBuildOutput         │
  │  └─ eqc + eqicon →               │
  │     tools/net10.0/               │
  └──────────────────────────────────┘
         │
         ▼
  *.nupkg — bin/Release/ en CI, o un feed local (ver abajo). La versión viene de
  Directory.Build.props (o del tag del release), nunca de un archivo del árbol


┌─────────────────────────────────────────────────────────────────────────────┐
│                        CONSUMIDOR (proyecto cliente)                        │
└─────────────────────────────────────────────────────────────────────────────┘

  MyApp.csproj
  └─ <Project Sdk="eQuantic.UI.Sdk">          ← esa línea es todo el pipeline
  global.json
  └─ { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }   ← el ÚNICO lugar de la versión
  (sin PackageReference: el SDK agrega los suyos)

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet restore                  │
  │                                  │
  │  NuGet instala los paquetes:     │
  │  ├─ eQuantic.UI.Sdk              │
  │  ├─ eQuantic.UI.Primitives       │
  │  ├─ eQuantic.UI.Code             │
  │  ├─ eQuantic.UI.Components       │
  │  ├─ eQuantic.UI.Charts           │
  │  ├─ eQuantic.UI.Web              │
  │  ├─ eQuantic.UI.Server           │  ◄── the runtime it serves, also as
  │  │  └─ tools/runtime/runtime.js  │      a file for the SDK to copy
  │  ├─ eQuantic.UI.Generators       │  (analyzer)
  │  └─ eQuantic.UI.Runtime.OsxArm64 │  ◄── Bun embedded here! ONE package,
  │     └─ tools/bun/bun-darwin.zip  │      chosen by OS + architecture
  └──────────────────────────────────┘

> **¿Qué Bun?** El `src/eQuantic.UI.Runtime/bun-toolchain.json` guarda la versión y un SHA-256 por
> plataforma, comprobados en cada corrida de pruebas. Los digests prueban que los bytes comiteados
> son los que el release publicó. La versión se verifica extrayendo el binario del host y
> ejecutándolo, porque un manifiesto que nadie compara con lo que describe se aparta de ello.
>
> Los seis paquetes de plataforma (`Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`,
> `LinuxArm64`) llevan la misma compilación. Un Bun distinto por arquitectura es cómo se consigue
> un bundle que solo falla en la máquina de una persona.
>
> Para actualizarlo: reemplaza los `.zip`, corre las pruebas una vez con
> `EQ_UPDATE_BUN_MANIFEST=1`, y lee el diff. Una versión que se movió con digests que no, es un error, y al revés también.

         │
         ▼
  ┌────────────────────────────────────────┐
  │  dotnet build                          │
  │                                        │
  │  wwwroot/_equantic/** no es Content:   │
  │  esta compilación lo escribe (paso 11) │
  │                                        │
  │  En el orden en que corren:            │
  │                                        │
  │  1. EqVectors                    │  (when Assets/ exists)
  │     └─ eqicon: *.svg → C#, antes de    │
  │        que el compilador lo lea        │
  │                                        │
  │  2. CoreCompile                        │
  │     └─ el C# de la app, target de .NET │
  │                                        │
  │  3. ResolveBunZipPath                  │
  │     └─ $(PkgeQuantic_UI_Runtime_       │
  │        OsxArm64)/tools/bun/*.zip       │
  │                                        │
  │  4. EnsureBunExtracted                 │
  │     └─ UnpackProgram: en la caché      │
  │        del usuario, bajo el SHA-256    │
  │        del zip, nunca a su lado        │
  │                                        │
  │  5. ResolveBunPath                     │
  │          └─ Define $(BunPath)          │
  │                                        │
  │  6. InstallBunPackages                 │
  │     ├─ <BunPackage> → bun add          │
  │         └─ Enlaza node_modules         │
  │                                        │
  │  7. EqRequireCompiler            │
  │         └─ falta eqc → EQ4002          │
  │                                        │
  │  8. EqCompile                  │
  │    └─ argumentos, uno por línea, en    │
  │        obj/…/equantic.eqc.rsp          │
  │     └─ dotnet eqc.dll                  │
  │        @obj/…/equantic.eqc.rsp         │
  │                                        │
  │  9. EqCopyRuntime                │  ◄── runtime.js deployment
  │       └─ el runtime.js servido,        │
  │          del paquete Server,           │
  │          a wwwroot/_equantic/          │
  │                                        │
  │ 10. EqWebAppIcon                 │  (when an AppIcon is declared)
  │     └─ eqicon →                        │
  │        wwwroot/_equantic/icons         │
  │                                        │
  │ 11. _EqOutputAsStaticWebAssets   │  ◄── the static web assets hook
  │     └─ wwwroot/_equantic/ como 8 a 10  │
  │       lo escribieron, sin mapas,       │
  │        definido como static web assets │
  │                                        │
  │  luego el pipeline de static web assets│
  │  los comprime y escribe los            │
  │  manifiestos: los de esta compilación  │
  └────────────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (el bundle del Server, byte a byte)
  ├─ *.js (componentes compilados, y los chunks que comparten)
  └─ *.js.map (solo en Debug, por defecto)
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet run                      │
  │                                  │
  │  El Server sirve:                │
  │  ├─ runtime.js (de Server.dll)   │
  │  └─ *.js (de wwwroot/_equantic)  │
  └──────────────────────────────────┘
         │
         ▼
  El navegador carga la aplicación
```

## Origen de Bun por componente

| Componente                    | Origen de Bun                                                     |
| ----------------------------- | ----------------------------------------------------------------- |
| **Runtime** (`-t:TestRuntime`) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árbol de código)    |
| **Server** (compilación del paquete) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árbol de código) |
| **SDK** (consumidor)          | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (caché de NuGet) |
| **SDK** (árbol de código)     | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` al lado de los archivos del propio SDK |

Todos ellos ejecutan el programa que contiene su zip desde la caché del usuario: `~/Library/Caches/eQuantic`
en macOS, `$XDG_CACHE_HOME/eQuantic` (o `~/.cache/eQuantic`) en Linux, `%LOCALAPPDATA%\eQuantic\Cache` en
Windows, en una carpeta con el nombre del SHA-256 del zip (`ProgramArchive`, en `eQuantic.UI.Sdk.Tasks`, al que
también pregunta el arnés de conformidad). Nada se escribe al lado del zip, así que una caché de paquetes puede
ser de solo lectura, venir dentro de una imagen o compartirse en un volumen, y un zip que pasa a otra
versión se descomprime de nuevo en lugar de quedar a la sombra del Bun que dejó uno anterior. La carpeta
aparece en un solo renombrado, entera, así que dos builds que empiezan a la vez en una caché limpia dejan una.
En un árbol de código la ruta está a un comando: `dotnet msbuild -restore src/eQuantic.UI.Runtime -t:ResolveEmbeddedBun -getProperty:_BunPath`.

## Requisitos del consumidor

El consumidor solo necesita:

- El SDK de .NET 10.0
- `dotnet restore` + `dotnet build`

**No se requiere Node.js, npm ni una instalación global de Bun.**

## Una biblioteca de clases compartida por los proyectos de una solución

*Desde 0.2.0-preview.62*

Una app que se le queda grande a un proyecto comparte código por una biblioteca de clases: los tokens
de su marca, un record, un componente que dos apps colocan. La app referencia la biblioteca con un
`ProjectReference` y no escribe nada más sobre ella.

```xml
<Project Sdk="eQuantic.UI.Sdk">
    <ItemGroup>
        <ProjectReference Include="../Shop.Common/Shop.Common.csproj" />
    </ItemGroup>
</Project>
```

Lo que una página USA de la biblioteca llega al navegador, como llegan los tipos propios de la app:

| La página                                    | El bundle contiene                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| lee `Palette.Cobalt`, un miembro estático    | un módulo `Palette`                                                             |
| ejecuta `new Cursor(3)`, un record           | un módulo `Cursor`, igual por valor allí también                                |
| coloca `new Wordmark()`, un componente       | un módulo `Wordmark`, renderizado en el servidor y reconstruido en la hidratación |
| recibe un `Receipt` de una Server Action     | el gemelo propio del record, que lee un `long`, una fecha y un `Guid` como lo que son |

Un tipo que esos tipos nombran cruza con ellos, en el proyecto en el que esté declarado. Un record de
un proyecto `Domain` que la biblioteca referencia y la app no, también es un módulo.

El código propio de la biblioteca lee los proyectos que la biblioteca referencia como los lee el
compilador de C#, cualquier cosa que lea de ellos: una constante, o un tipo que usa solo dentro de un
método. Qué proyecto referencia a cuál se toma de lo que restore escribió para la app, y los
ensamblados no pueden decirlo: una constante se copia en el código que la lee, así que una biblioteca
que lee solo una constante de un proyecto no nombra ninguna referencia a ese proyecto.

**El build lee lo que compiló el compilador de C#** (*Desde 0.2.0-preview.69*). Para la app y para cada
proyecto que referencia, eqc recibe los elementos `Compile` y el `DefineConstants` del proyecto tal como los
evaluó MSBuild, entre ellos los símbolos implícitos de su target framework. Un archivo que el proyecto quita
con `<Compile Remove>` no es un módulo, un archivo que enlaza desde fuera de su carpeta lo es, `#if DEBUG` toma
la rama que compila la configuración, en cada proyecto según sus propios símbolos, y un build de Release lee
sus propios usings generados, no los de un build de Debug junto a ellos.

**Solo lo que el código del navegador alcanza se compila.** La compilación escribe los tipos propios
de la app y sigue lo que ellos importan, hasta que ningún import queda sin cumplir. Una clase de la
biblioteca que ninguna página nombra nunca se compila para el navegador, así que un proyecto Domain o
Persistence cuesta lo que las páginas usan de él y no reporta nada, sea lo que sea que contenga
además. El cuerpo de una Server Action no cruza, ni tampoco un método marcado `[ServerOnly]`, así que
los dos nombran libremente el código de servidor de la biblioteca: una Server Action que mapea el
`Order` del Domain al `Order` propio de la app alcanza el de la app y nada del Domain. Un nombre para
el que la compilación no escribe nada tampoco alcanza nada: uno dentro de `nameof`, uno en un
atributo, y una constante, que se escribe como su valor.

Un tipo alcanzado se sujeta a las reglas a las que se sujetan los tipos propios de la app:

- Lo que un navegador no puede ejecutar se rechaza en el archivo PROPIO de la biblioteca, con el
  diagnóstico que el mismo código levanta en la app. Una clase que lee un archivo es `EQ2112`.
- Un tipo o un miembro marcado `[ServerOnly]` se rechaza donde la página lo nombra (`EQ2010`), y
  también una llamada a través del miembro de interfaz que tal método implementa o del método que
  sobrescribe, incluida la llamada de la propia biblioteca cuando la app cumple ese contrato en el servidor.
- Un módulo se nombra por su tipo, así que dos tipos ALCANZADOS de un mismo nombre se rechazan,
  nombrando los dos archivos (`EQ1005`). Un tipo que nada alcanza no choca con nada.

Un record de un proyecto referenciado que una Server Action responde tiene como gemelo el record entero,
como lo tiene un record propio de la app, así que un método suyo que un navegador no puede ejecutar
rompe la compilación en ese método, aunque ninguna página lo llame. Hasta que un miembro pueda dejarse
fuera de un gemelo ([#826](https://github.com/eQuantic/equantic-ui/issues/826)), mantén ese método fuera
del tipo que la página lee: un método de extensión en una clase propia se llama igual.

Cada proyecto conserva su propio ámbito de C#: las directivas `global using` de una biblioteca y sus
tipos internos son suyos, y los de la app son de la app. Un tipo interno que la biblioteca abre a la
app con `InternalsVisibleTo` cruza como lo hace uno público. Esa declaración nombra el ENSAMBLADO de
la app, y la compilación conoce la app por el nombre al que su proyecto evalúa, así que una app cuyo
archivo de proyecto pone un `<AssemblyName>` distinto de su propio nombre es el amigo que la
biblioteca nombró.

### Lo que carga una base suya

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Un componente de la app puede derivar de una clase de la biblioteca que carga sus datos en el servidor, y una página puede
colocar un componente de la biblioteca que lo hace. Lo que uno u otro cargó está en el navegador como estaba en el
servidor, incluido un campo privado de la biblioteca, y ninguno de los dos proyectos escribe nada para ello:

```csharp
// Shop.Common: loads the rate, and keeps it to itself
public interface IRates { Task<decimal> TodayAsync(CancellationToken cancellationToken); }

public abstract class LiveRate : StatelessComponent, IServerPrefetch
{
    private decimal _rate;

    protected string Rate => $"1 EUR = {_rate} USD";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _rate = await services.GetRequiredService<IRates>().TodayAsync(cancellationToken);
}

// Shop: draws it
public sealed class RateLine : LiveRate
{
    public override VisualNode Build(ComponentContext context) => Text(Rate);
}
```

La compilación escribe lo que lleva un componente así en `_equantic/hydration.json`, junto a su módulo, y el servidor lo lee
de ahí. `dotnet publish` se lo lleva con el resto de la carpeta, y un servidor que no lo encuentra dice en su registro qué
componente y qué base se quedan sin sus datos.

El componente de la biblioteca sigue las reglas que sigue el de la app, en el archivo de la propia biblioteca: un valor del
servidor que la compilación no puede seguir es [`EQ2114`](Diagnostics-es), y un objeto que cada lado crea para sí, rellenado
en el servidor, es [`EQ2117`](Diagnostics-es). Un tipo de un paquete que no trae su código fuente no puede ser base: nada lo
escribe para el navegador, así que un componente o un record que deriva de él es [`EQ2004`](Diagnostics-es), y también
cualquier otra clase que derive, donde el código del navegador la nombra. Una clase que solo usa el servidor compila.
Referencia el proyecto en el que está escrita la base.

### Sus iconos

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="IsInlinedGlyph" src="src/eQuantic.UI.Compiler" -->

Un componente de la biblioteca puede dibujar un glifo de un paquete de iconos, y el bundle lleva los datos de ese
glifo donde la biblioteca lo nombra, como en las páginas de la propia app. Es así tanto si la app referencia el
paquete como si solo lo hace la biblioteca.

### Sus cadenas

Un componente de la biblioteca lee sus cadenas del `.resx` propio de la biblioteca. Los catálogos de
la app contienen las claves que leyó, en toda cultura para la que la biblioteca tiene un `.resx`, y
ninguna otra clave de ese catálogo. La app y la biblioteca pueden tener cada una un `Strings` con un
`Title`: cada lectura muestra el texto de su propio proyecto.

### Escribir la biblioteca

La biblioteca es un proyecto ordinario de .NET. Uno que contiene componentes referencia la biblioteca
de componentes, en la versión que tiene el SDK de la app, y trae las fábricas al ámbito:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Components" Version="(the SDK's version)" />
        <Using Include="eQuantic.UI.Components.UI" Static="true" />
    </ItemGroup>
</Project>
```

Un proyecto que no contiene ningún componente, un Domain, no referencia nada de eQuantic.UI.

### Lo que todavía no está

- Un `[Page]` o un `[ServerAction]` declarado en la biblioteca
  ([#819](https://github.com/eQuantic/equantic-ui/issues/819)).
- Lo que un generador de código fuente escribe en la biblioteca no llega a la compilación
  ([#820](https://github.com/eQuantic/equantic-ui/issues/820)).
- Un estático de un tipo de un PAQUETE, para el que la compilación no tiene fuente, se rechaza donde
  una página lo lee, lo llama o lo construye (`EQ2004`): léelo en una `[ServerAction]`, o referencia el
  proyecto en el que está escrito.

`samples/SharedLibrary` es esta sección como tres proyectos: una app web, la biblioteca que referencia
y el proyecto que esa biblioteca referencia.

## Desarrollar el framework: ningún paquete en absoluto

Una compilación desde el árbol propio del repositorio, los samples, un scaffold bajo prueba, nunca
pasa por un paquete. (El sitio web NO es uno de estos: `equantic-web` consume paquetes publicados
por `global.json`, como cualquier otro consumidor. La sección de después de la siguiente es cómo un
repo fuera de este árbol consigue el bucle sin paquetes de todos modos.) `Sdk.props` ve el árbol de
código al lado y cambia todo `PackageReference` por un `ProjectReference`; `Sdk.targets` ejecuta el
`eqc` y el `eqicon` que el grafo acaba de compilar, y copia `runtime.js` de
`src/eQuantic.UI.Server/wwwroot/runtime.js`, que el `BundleRuntime` del proyecto Server escribe antes
de cada compilación del Server. No hay feed local que llenar, ni caché que limpiar, ni paso de pack
entre una edición y el sample que la muestra:

```bash
dotnet build samples/DefaultUIDashboard
```

El mecanismo, `_EqSourceTree` y los bordes de herramientas, está descrito en
[Arquitectura de paquetes](PackageArchitecture-es#escenario-de-desarrollo-árbol-de-código). La sección de
abajo es para la OTRA pregunta: ¿sobrevive el cambio al camino real del consumidor?

### El lenguaje en que se escribe el framework

Los proyectos del propio framework (los que están directamente en `src/` y `tests/`) se escriben en C# 15
sobre .NET 10. El restore trae el compilador, `Microsoft.Net.Compilers.Toolset` 5.9.0, así que quien
contribuye no instala nada y `global.json` se queda donde está. Su `LangVersion` es `preview`, porque
5.9.0 todavía no conoce `15`, y el compilador de .NET 11 (5.12.0) no carga en el MSBuild del SDK de
.NET 10. Un proyecto que declara un `union` o un tipo `closed` fija `<EqCSharp15Types>true</EqCSharp15Types>`,
que compila en él, internos, los tres tipos que el lenguaje pide al runtime.

Nada de esto llega a una app. Los samples y las plantillas compilan con el compilador del propio SDK de
.NET y C# 14, los paquetes no dependen de ningún compilador, y ningún tipo que una app ve es un union ni un
tipo closed: una prueba lee los ensamblados publicados y falla ante uno. Un IDE cuyo Roslyn es más antiguo puede
subrayar la sintaxis nueva en el código del framework mientras el build pasa.

## El mismo bucle desde OTRO repositorio

Una app desarrollada junto al SDK, un repo consumidor, no un sample, quiere lo mismo que consiguen los
samples: editar el framework, recompilar la app, verlo. Puede tenerlo, y el mecanismo es el que los
samples ya usan y no algo nuevo. `_DevRootDir` es relativo a donde `Sdk.props` ESTÁ FÍSICAMENTE, así
que importar el SDK por ruta desde cualquier lugar aterriza la sonda dentro del árbol y el modo de
desarrollo se enciende.

Cuatro cosas de esto no son adivinables, y cada una se midió en vez de razonarse.

**El modo de desarrollo alcanza solo al proyecto que importa el SDK.** En una solución de una cabeza
más bibliotecas, cambiar la cabeza sola te da la peor mitad del trato: la app CORRE contra tu árbol de
trabajo mientras las bibliotecas todavía COMPILAN contra el paquete fijado, así que en el momento en
que cambias una API, la cosa para la que el bucle existe, las bibliotecas compilan limpio y la app
falla en tiempo de ejecución con un miembro que falta. Todo proyecto que referencia eQuantic.UI tiene
que bifurcarse.

**La propiedad tiene que fijarse antes del import del SDK, así que `Directory.Build.props` es
demasiado tarde para la cabeza.** `Directory.Build.props` lo importan los props propios de
`Microsoft.NET.Sdk`, que el SDK de eQuantic importa en su parte de arriba: para cuando se lee, el
`<Import>` condicional de la cabeza ya se ha evaluado y saltado. Esto falla EN SILENCIO: obtienes
paquetes publicados creyendo que estás sobre el árbol, y lo descubres depurando otra cosa.

**Un archivo de props compartido que importan tanto la cabeza como `Directory.Build.props` necesita un
centinela**, o MSBuild levanta `MSB4011` por el segundo import.

**El brazo de paquetes publicados necesita `global.json`.** Sin que `msbuild-sdks` fije una versión, el
camino de reserva falla con `MSB4236: The SDK could not be found` y un mensaje del resolvedor que no
menciona la fijación que falta.

La forma entera, cuatro archivos:

```xml
<!-- EqDev.props — la única definición, leída por la cabeza Y por Directory.Build.props -->
<Project>
    <PropertyGroup>
        <_EqDevPropsImported>true</_EqDevPropsImported>
    </PropertyGroup>
    <PropertyGroup Condition="'$(EqDevRoot)' == ''">
        <_EqDevCandidate>$(MSBuildThisFileDirectory)../equantic-ui</_EqDevCandidate>
        <EqDevRoot Condition="Exists('$(_EqDevCandidate)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">$(_EqDevCandidate)</EqDevRoot>
    </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Build.props -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)EqDev.props" Condition="'$(_EqDevPropsImported)' != 'true'" />
    ...
</Project>
```

```xml
<!-- La CABEZA: un <Project> desnudo, porque el atributo Sdk no puede llevar una Condition -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)../../EqDev.props" />

    <Import Project="$(EqDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.props" Condition="'$(EqDevRoot)' != ''" />
    <Import Project="Sdk.props" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EqDevRoot)' == ''" />

    <PropertyGroup>
        <OutputType>Exe</OutputType>
    </PropertyGroup>

    <Import Project="$(EqDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.targets" Condition="'$(EqDevRoot)' != ''" />
    <Import Project="Sdk.targets" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EqDevRoot)' == ''" />
</Project>
```

```xml
<!-- Toda BIBLIOTECA que referencia eQuantic.UI se bifurca igual -->
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup Condition="'$(EqDevRoot)' == ''">
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Primitives" Version="(the SDK's version)" />
    </ItemGroup>
    <ItemGroup Condition="'$(EqDevRoot)' != ''">
        <ProjectReference Include="$(EqDevRoot)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj" />
    </ItemGroup>
</Project>
```

Comprueba que tomó, en vez de asumirlo: el fallo es silencioso:

```bash
dotnet msbuild src/App/App.csproj -getProperty:_EqSourceTree          # true
dotnet msbuild src/Lib/Lib.csproj -t:ResolveReferences -getItem:ReferencePath | grep Primitives
# → .../equantic-ui/src/eQuantic.UI.Primitives/bin/... y NO ~/.nuget/packages/
```

Lo que cuesta: la primera compilación compila el framework entero desde la fuente, y un árbol roto se
vuelve una compilación de app rota. La guarda `Exists(...)` es lo que mantiene a CI y a un clon limpio
sobre paquetes publicados.

**Agregar tu propio proyecto a tu propia solución puede arrastrar este repo dentro de ella.**
`dotnet sln add` lee el csproj, ve los `ProjectReference` del modo de desarrollo y arrastra
`eQuantic.UI.Primitives`, `Components` y el paquete de iconos a TU `.sln`. Inofensivo hasta que
alguien compila el brazo de reserva, donde esas rutas no existen y la solución deja de cargar.
Comprueba el `.sln` después de agregar un proyecto, o agrégalo con `--in-root` y deja las referencias
fuera.

## Consumir un SDK no publicado desde paquetes locales

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

Valida un cambio del framework en una app REAL, paquetes, `global.json`, restore, el camino entero del
consumidor, sin cortar una versión ni ejecutar un pipeline. El primer consumidor de la pista W probó su
migración así: fotogramas idénticos byte a byte desde la compilación del paquete y desde la compilación
de la fuente.

En el checkout del framework:

```bash
dotnet pack -c Release -p:PackageVersion=1.0.0-dev -o artifacts/local-feed
```

`1.0.0-dev` nunca choca con una versión publicada, los dos SDK derivan la versión de todo paquete
hermano de la suya propia, y ni los samples ni las pruebas se empaquetan: el feed es todo producto. En
la app:

- `global.json`: `{ "msbuild-sdks": { "eQuantic.UI.Sdk.Native": "1.0.0-dev" } }` (o `eQuantic.UI.Sdk`)
- `nuget.config`: `<clear />`, luego el feed local PRIMERO, nuget.org después
- el archivo de proyecto: `Sdk="eQuantic.UI.Sdk.Native"`, sin atributo de versión

Después de cada repack, limpia la copia en caché y restaura otra vez: NuGet nunca vuelve a descargar
una versión que ya tiene. `EqClearCache` vive en el `Directory.Build.targets` del framework, así
que ejecútalo desde ese checkout (alcanza todo proyecto por la solución); quita todo paquete
`equantic.*` de la caché de NuGet de forma reactiva:

```bash
dotnet msbuild -t:EqClearCache
```

```bash
dotnet restore --force
```

Prueba sin cabeza para una app nativa, sin ventana: `--Eq:Photon:ScreenshotPath out.png`.

## Archivos clave

| Archivo               | Responsabilidad                                                  |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Agrega los paquetes del framework, o, al lado de un árbol de código, los PROYECTOS del framework y los dos bordes de herramientas (`_EqSourceTree`) |
| `Sdk/Sdk.targets`     | Encuentra las herramientas (`_EqSourceTree`: la compilación del árbol o el `tools/` del paquete), resuelve Bun, instala los items `<BunPackage>`, compila componentes (con los mapas de fuente que `EqSourceMaps` pide, y ninguno en una publicación), copia runtime.js, escribe los vectores y el icono de la app, define su carpeta de salida como static web assets; falla por nombre cuando falta una herramienta (EQ4001, EQ4002) |
| `Runtime.csproj`      | El TypeScript del runtime y su prueba: `-t:TestRuntime` ejecuta `bun install --frozen-lockfile`, `tsc` y `vitest run` por el bun incrustado. No empaqueta nada y no se empaqueta (`IsPackable=false`) |
| `Server.csproj`       | El único escritor del runtime: empaqueta `boot.ts` → `wwwroot/runtime.js` antes de cada compilación, lo incrusta (servido en `/_equantic/runtime/<set hash>/runtime.js`) y empaqueta el mismo archivo como `tools/runtime/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Empaqueta el ejecutable de Bun comprimido para un SO y una arquitectura |
| `Sdk.csproj`          | Empaqueta `Sdk/`, y reúne `eqc` y `eqicon` en `tools/net10.0/` desde los proyectos de herramienta que referencia como bordes |

## Targets de MSBuild (orden de ejecución)

### En el SDK (consumidor)

En el orden en que corren en un `dotnet build`:

1. **EqRequireIconTool** / **EqVectors** - Cuando existe `Assets/`, antes del compilado de C#: falla con `EQ4001` si falta `eqicon.dll`, si no escribe `Assets/**/*.svg` como `Vectors.g.cs`
2. **CoreCompile** - El compilado de C# de la app, el target propio del SDK de .NET; todo lo de abajo corre después de él
3. **ResolveBunZipPath** - Encuentra el .zip de Bun en la caché de NuGet (o al lado del SDK en un árbol de código)
4. **EnsureBunExtracted** - Descomprime el ejecutable en la caché del usuario, en una carpeta con el nombre del SHA-256 del zip, nunca al lado del zip (`UnpackProgram`)
5. **ResolveBunPath** - Define `$(BunPath)` para su uso posterior
6. **InstallBunPackages** - Instala los items `<BunPackage>` por `bun add` (ver [BunPackage](BunPackage))
7. **EqRequireCompiler** - Falla con `EQ4002` cuando `eqc.dll` no está donde dice `EqcCliPath`
8. **EqCompile** - Transpila C# → TypeScript → JavaScript
9. **EqCopyRuntime** - Copia el runtime.js servido desde el paquete Server (al lado de un árbol de código, el `wwwroot/runtime.js` del proyecto Server) a wwwroot/\_equantic/, y borra un `equantic.css` que un SDK anterior dejó ahí
10. **EqWebAppIcon** - Cuando se declara un icono de app: escribe los tamaños del icono, el `favicon.ico` de la pestaña y el manifiesto web
11. **_EqOutputAsStaticWebAssets** - Define `wwwroot/_equantic/` como static web assets desde lo que escribieron 8 a 10, sin los mapas

Los pasos 3 a 10 corren donde corren por el último. `_EqOutputAsStaticWebAssets` se cuelga de
`$(GenerateComputedBuildStaticWebAssetsDependsOn)`, el gancho propio del pipeline de static web assets
para los activos que una compilación genera, que corre después de `CoreCompile` y antes de que el
pipeline resuelva sus entradas, y depende del compilador, de la copia del runtime y del icono de la
app. `EqCompile` todavía declara `BeforeTargets="Build"`, y para entonces ya ha corrido.

La carpeta no es `Content` por la misma razón. El pipeline registra lo que `wwwroot/` contiene mientras
el proyecto se evalúa, y la compilación entonces reescribe esta carpeta: un archivo registrado y luego
borrado rompería la compresión de la siguiente publicación, y eso es todo mapa que una compilación
Release quita, y todo chunk compartido que bun renombra cuando cambia un componente que dos páginas
comparten, en la secuencia más ordinaria que hay: editar, luego publicar. Definida desde el disco una
vez que sus escritores han corrido, la carpeta llega a la compresión, a los manifiestos y a la
publicación como esta compilación la escribió, y solo eso. Una publicación con `--no-build` carga el
manifiesto de la compilación en su lugar, así que lleva los archivos que la última compilación escribió.
Con `EqEnableCompilation=false` no aplica ninguna de las dos mitades, y los archivos de la
carpeta se quedan como `Content` ordinario.

### En el SDK (publicación del consumidor)

1. **_EqKeepSourceMapsOutOfPublish** - Después de `ComputeResolvedFilesToPublishList`: saca todo `.map` bajo `wwwroot/_equantic/` de `ResolvedFileToPublish`, diga lo que diga `EqSourceMaps`. Los mapas tampoco están entre los web assets de arriba, así que esta es la segunda línea

### En Runtime (`-t:TestRuntime`)

1. **ResolveBunForRuntime** - Encuentra el Bun incrustado en el árbol de código
2. **TestRuntime** - `bun install --frozen-lockfile`, luego `tsc` y `vitest run`. Aquí no se empaqueta nada

### En Server (compilación del paquete)

1. **ResolveBunForServer** - Encuentra el Bun incrustado en el árbol de código
2. **BundleRuntime** - Compila boot.ts → wwwroot/runtime.js, antes de cada compilación
3. **CollectServedRuntime** - En el pack, pone el wwwroot/runtime.js que la compilación escribió bajo tools/runtime/runtime.js, y nunca vuelve a empaquetar

## Arquitectura de paquetes y autocontención

eQuantic.UI sigue una **arquitectura de paquetes autocontenida** en la que cada paquete gestiona sus propios artefactos. El SDK actúa como orquestador, referenciando otros paquetes por las propiedades `$(Pkg*)` de NuGet.

### Principios de la arquitectura

**Antes (problemático):**

```
SDK Package ❌
├─ Embedded runtime.js (copied from Server)
└─ Embedded *.cs files (copied from Components)
```

Problemas: acoplamiento fuerte, conflictos de versión, duplicación de artefactos

**Después (correcto):**

```
Server Package ✅
└─ tools/runtime/runtime.js (the runtime it serves, as a file)

Components Package ✅
└─ tools/strings/*.resx (los textos que dicen los componentes)

SDK Package ✅
└─ References other packages via $(PkgeQuantic_UI_*)
```

Beneficios: desacoplamiento, versionado correcto, sin duplicación

### Despliegue de runtime.js

**1. Empaquetado (desarrollo)**

Toda compilación de **eQuantic.UI.Server** escribe el bundle, y el compilador lo incrusta; en el pack
un target reúne el mismo archivo. Un `<Content Condition="Exists(…)">` estático se evaluaría antes de
que el bundle exista en una compilación limpia, y el target reúne lo que la compilación escribió sin
volver a empaquetar, así que un pack sin compilación no puede escribir un segundo bundle después del
incrustado:

```xml
<!-- eQuantic.UI.Server.csproj -->
<PropertyGroup>
  <TargetsForTfmSpecificContentInPackage>$(TargetsForTfmSpecificContentInPackage);CollectServedRuntime</TargetsForTfmSpecificContentInPackage>
</PropertyGroup>

<ItemGroup>
  <!-- una SALIDA DE COMPILACIÓN, nunca un archivo comiteado -->
  <None Remove="wwwroot/runtime.js" />
  <EmbeddedResource Include="wwwroot/runtime.js">
    <LogicalName>eQuantic.UI.Server.runtime.js</LogicalName>
  </EmbeddedResource>
</ItemGroup>

<Target Name="CollectServedRuntime">
  <ItemGroup>
    <TfmSpecificPackageFile Include="wwwroot/runtime.js" PackagePath="tools/runtime/runtime.js" />
  </ItemGroup>
  <Error Condition="!Exists('wwwroot/runtime.js')"
    Text="eQuantic.UI.Server: wwwroot/runtime.js was not produced, and the package would ship no runtime." />
</Target>

<Target Name="BundleRuntime" BeforeTargets="BeforeBuild" DependsOnTargets="ResolveBunForServer">
  <MakeDir Directories="wwwroot" />
  <Exec Command="&quot;$(_BunPath)&quot; build ../eQuantic.UI.Sdk/Resources/boot.ts --outfile wwwroot/runtime.js --minify-syntax --minify-whitespace" />
</Target>
```

El paquete que sirve el runtime es el que lo entrega, así que lo que se le sirve a una app y lo que su
compilación copia son un solo archivo.

**2. Despliegue (compilación del consumidor)**

Durante `dotnet build`, el target **EqCopyRuntime** del SDK se ejecuta:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime" AfterTargets="EqCompile"
        Condition="'$(EqEnableCompilation)' == 'true'">
  <PropertyGroup>
    <!-- El archivo del paquete Server, por una propiedad de NuGet -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Server)' != ''">$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>

    <!-- Al lado de un árbol de código: la salida de compilación del proyecto Server -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EqOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version $(_EqVersion)) at tools/runtime/runtime.js; try 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" SkipUnchangedFiles="true" />
  <!-- la hoja de estilos base que un SDK anterior copiaba aquí, que ninguna página enlazaba -->
  <Delete Files="$(MSBuildProjectDirectory)/$(EqOutputPath)equantic.css" />
</Target>
```

Una app en ejecución nunca lee esta copia: el Server responde `/_equantic/runtime/<set hash>/runtime.js` con el bundle que
incrusta, por delante de los archivos estáticos. La copia es para las herramientas que cargan los
módulos de una app fuera de un servidor (la vista previa de VS Code lee
`wwwroot/_equantic/runtime/<set hash>/runtime.js`), que es por lo que es ese bundle, byte a byte.

### Los textos de los componentes

**1. Empaquetado (desarrollo)**

Durante el `dotnet pack` de **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

El paquete Components incrusta los textos que dicen sus componentes, y ninguna fuente: la compilación de una aplicación lee los tipos en el ensamblado.

**2. Compilación (compilación del consumidor)**

Durante `dotnet build`, el target **EqCompile** del SDK se ejecuta:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCompile" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- El paquete Components, por una propiedad de NuGet -->
    <_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

    <!-- Reserva al árbol de código (solo en desarrollo) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_EqcLibraryStringsDir
        Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version $(_EqVersion)) at tools/strings/; try 'dotnet restore --force'."
         Condition="'$(_EqcLibraryStringsDir)' == '' Or !Exists('$(_EqcLibraryStringsDir)')" />

  <!-- A eqc se le entrega un archivo, un argumento por línea, entre ellos los ensamblados exactos
       contra los que csc compila (refs), así que el modelo semántico de eqc coincide con la
       compilación real -->
  <WriteLinesToFile File="$(_EqcArgumentsPath)" Lines="@(_EqcArgument->'%(Value)')" Overwrite="true" />
  <!-- Dos argumentos: el compilador, y ese archivo por su ruta completa -->
  <RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
</Target>
```

En `Sdk.targets` esto son tres targets, encadenados: lo que eqc lee (la carpeta de la aplicación, los textos de la biblioteca y las listas
de las referencias, los paquetes de iconos y los proyectos referenciados), el archivo de respuesta, y
eqc mismo. eqc se inicia con `RunProgram`, la tarea con la que el SDK inicia todo programa: el
compilador y el archivo de respuesta por su ruta completa, como una lista de argumentos, sin ningún
shell entre la compilación y el programa. El `Exec` propio de MSBuild escribe su comando en un script
que un shell lee primero, y ese shell lee un nombre de ensamblado `Cash$Flow` como `Cash`. Así que un
nombre o una carpeta que contiene un `$`, una tilde invertida o una comilla, simple o doble, llega a eqc
tal cual, y a bun después de él, al que eqc entrega cada ruta como un argumento propio (*Desde
0.2.0-preview.62*).

Lo mismo vale para todo otro programa que los dos SDK inician: el `chmod` y el `bun add` de bun,
`eqicon`, `git` en un árbol de código, y en macOS `codesign`, `ditto`, `notarytool`, `stapler` y
`hdiutil`. Un argumento es un item cuyo metadato `Value` contiene el texto, después de su metadato
`Option` cuando nombra uno, así que MSBuild ni lo parte en un punto y coma ni expande un comodín en él.
Las tareas se entregan dentro de los paquetes del SDK, bajo `tools/netstandard2.0/`, y un programa que
falla sin un error propio es `EQ4004`, nombrando los argumentos con los que se inició.

`BeforeTargets="Build"` es lo más tarde que el target puede correr. En una compilación corre más
temprano, justo después de `CoreCompile`, porque el target que define la carpeta de salida como static
web assets depende de él (ver el orden de ejecución de arriba).

### Beneficios arquitectónicos clave

- **Desacoplamiento**: el SDK no incrusta artefactos de otros paquetes
- **Versionado correcto**: el SDK lee los artefactos de cualquier versión que NuGet resolvió, nunca lleva una copia que pueda discrepar del paquete instalado
- **Sin duplicación**: cada artefacto existe solo en su paquete de origen
- **Flexibilidad**: los paquetes evolucionan de forma independiente sin acoplamiento fuerte
- **Interfaz clara**: el SDK referencia paquetes por propiedades de NuGet bien definidas (`$(Pkg*)`)
- **Reserva de desarrollo**: las rutas del árbol de código funcionan para el desarrollo del framework

### El núcleo del runtime y el runtime de desarrollo

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Una página alcanza el runtime como un solo módulo desnudo, `@equantic/runtime`, que el import map del shell apunta a
`/_equantic/runtime/<set hash>/runtime.js`. Ese archivo es la entrada del NÚCLEO, y el núcleo es la entrada y los chunks
que importa estáticamente, que el navegador descarga con ella; la sección de abajo dice cómo se construye el conjunto.
Una segunda entrada, `runtime.dev.js`, es el mismo núcleo con el bucle de desarrollo (la superposición de errores y la
captura de los campos de una página alrededor de un hot reload), escrita desde `boot.dev.ts` por el mismo build; el
import map del servidor la nombra en su lugar en Development y con hot reload, así que una página de producción no carga
ni un byte del bucle de desarrollo. Las dos entradas importan los mismos chunks del núcleo, así que el bucle lee las
propias clases del runtime e `instanceof` responde verdadero.

**Lo que cumple el núcleo**

- **Lo que una página carga primero**: el núcleo, y nada de la biblioteca de componentes, cuyos módulos llegan con la página que los alcanza. [Rendimiento](Performance-es) tiene el núcleo medido en cada paso desde 0.2.0-preview.80 y lo que descarga cada página del sample del dashboard.
- **Tamaño**: un presupuesto, no un número citado aquí. `ServedRuntimeBudgetTests` comprime con gzip cada archivo del núcleo como el Server lo incrusta (`CompressionLevel.SmallestSize`), los suma y compara la suma con el registro en `tests/eQuantic.UI.Server.Tests/Budgets/served-runtime.json`: un crecimiento de más del 1 % falla, y también un encogimiento de más del 5 %, que fija una ganancia. Un cambio que pasa de uno de los dos escribe su propio delta junto a la base, `Budgets/served-runtime/<branch>.json`, con `EQ_UPDATE_RUNTIME_BUDGET=1` y `EQ_RUNTIME_BOUGHT` diciendo qué compraron los bytes, y una release suma los deltas en la base (`./scripts/fold-runtime-budget.sh`), así que dos pull requests nunca reescriben el mismo número

Los módulos de página son el caso opuesto. eqc ejecuta bun con `--splitting`, así que lo que dos o más
módulos comparten es un chunk nombrado por uno de ellos con un hash (`NotFoundScreen-<hash>.js` en el
sample del dashboard es su shell de consola, no un segundo tipo de ese nombre), y se carga una vez,
con la primera página que lo necesita. Sus tamaños se reportan en vez de acotarse, ya que un módulo de
página es el código propio de la app: CI escribe el tamaño de cada uno, crudo y comprimido con gzip, en
el resumen del job de todo pull request.

bun calcula ese hash de lo que el chunk contiene y de la ruta de cada uno de sus módulos, tomada de la
carpeta en la que bun corre. Así que eqc ejecuta bun en la carpeta del proyecto, donde sea que eqc
mismo corra, y un chunk conserva su nombre de una compilación a la siguiente mientras lo que contiene
siga siendo lo mismo.

#### Dos builds del Server a la vez

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RuntimeSetLock" src="src/eQuantic.UI.Compiler" -->

Dos builds del Server desde un mismo checkout, en dos configuraciones cualesquiera (`dotnet watch` recompilando
Debug junto a `dotnet test -c Release`), escriben el conjunto de uno en uno. `eqc runtime-set` retiene su carpeta de
trabajo y `wwwroot/runtime/` durante toda su ejecución, como sea que un build las nombre, por un enlace o con otras
mayúsculas, y el segundo build espera, diciendo "another build is writing the runtime's set", y luego encuentra el
conjunto en su sitio. Un build que no logra retenerlas en diez minutos falla, nombrando la carpeta y el proceso que la
retiene.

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
