# Seguridad y Server Actions

> 🌐 Esta página en: [English](Security) · [Português](Security-pt-BR) · **Español** · [Français](Security-fr) · [Deutsch](Security-de)

eQuantic.UI facilita la comunicación entre el cliente y el servidor a través de **Server Actions**, asegurando al mismo tiempo que ese puente sea seguro por defecto.

## ⚡ Server Actions

Una Server Action es un método C# definido en un componente que se puede invocar directamente desde el navegador. El compilador genera automáticamente el puente de llamada (Fetch API) y el middleware del servidor resuelve la ejecución.

### Ejemplo:

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Lógica ejecutada solo en el servidor
    return await _users.Delete(userId);
}
```

### Cuánto espera el navegador

El navegador espera 30 segundos por una action y luego abandona la llamada: el `await` de la página
lanza "Server action timed out", aunque el servidor sigue y termina el trabajo, salvo que la action reciba un
`CancellationToken`, que el servidor cancela entonces ([Detener una acción](WhereCodeRuns-es#detener-una-acción)). Una action lenta pero
acotada indica su propia espera, en segundos (*desde 0.2.0-preview.73*):

```csharp
[ServerAction(TimeoutSeconds = 120)]
public async Task<Report> BuildReport(int year) {
    // Un informe que tarda uno o dos minutos
    return await _reports.Build(year);
}
```

El build lee el valor como una constante (`2 * 60` y una `const` incluidas) y la llamada se lo entrega al
navegador. 0, o ningún valor, mantiene los 30 segundos, y un valor por debajo de 0 o por encima de 600
hace fallar el build con [`EQ2017`](Diagnostics-es). El servidor del SDK no limita ninguna action,
pero los límites de tiempo de la propia app (`UseRequestTimeouts`) y un proxy inverso delante de ella pueden cortar la
petición antes (muchos la cortan a los 60 o 100 segundos). Un
trabajo sin límite debe volver enseguida y enviar su resultado después, por un [`ServerTopic<T>`](ServerEvents-es).

## 🔒 Una página que exige autorización

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="WithPageAuthorization" src="src/eQuantic.UI.Server" -->

```csharp
[Page("/backoffice/queue")]
[Authorize(Policy = "Backoffice")]
public sealed class VerificationQueuePage : StatefulComponent, IServerPrefetch { … }
```

Los mismos `[Authorize]` y `[AllowAnonymous]` que toma una Server Action guardan una página. Su ruta
los lleva como metadatos de endpoint, como lo haría `RequireAuthorization`, así que la autorización de
ASP.NET Core decide con los esquemas y las políticas que la aplicación configuró
(`AddAuthentication`, `AddAuthorization`):

- una carga completa anónima es desafiada por el esquema por defecto, la redirección de OpenID
  Connect para iniciar sesión, por ejemplo;
- quien ha iniciado sesión sin la política recibe un 403;
- una navegación de cliente hacia la página recibe un 401 o un 403 en lugar de la página, y el router
  entonces carga la ruta por completo, así que el desafío o el 403 ocurre como ocurriría en cualquier
  visita;
- una petición rechazada nunca llega a la página: su `IServerPrefetch` no corre, y ninguno de sus
  campos se escribe en el HTML.

`[Authorize]` sin política pide solo que haya sesión iniciada. Bajo una `FallbackPolicy` para toda la
aplicación, una página marcada `[AllowAnonymous]` (la página de inicio de sesión) sigue sirviéndose, y
también el runtime y los módulos de página que necesita. Un `[Authorize]` a nivel de clase guarda la
página además de sus Server Actions.

A las páginas 404 y 500 que registra una aplicación se les hace la misma pregunta antes de dibujarlas
en lugar de una ruta, igual que la hacen sus propias rutas: una página que no nombra requisito alguno
está bajo la `FallbackPolicy`, la petición es el recurso de la política, y una página que quien visita
no puede ver no se dibuja, ni corre su `IServerPrefetch`.

## 🛡️ Capas de protección

### 1. Autorización (RBAC)

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxRequestBodySize { get; set; }" src="src/eQuantic.UI.Server" -->

Una Server Action se autoriza con la misma regla que una página: el `[Authorize]` y el `[AllowAnonymous]` del SDK y los de ASP.NET Core, combinados en una sola política y decididos por la autorización de la propia app, con los esquemas y las políticas que configuró.

- Una acción lee los atributos de su componente y después los de su método, y gana el más cercano: un `[AllowAnonymous]` en el método la abre, exija lo que exija su componente, y un `[Authorize]` en el método la cierra, lleve su componente el `[AllowAnonymous]` que lleve. Dos `[Authorize]` en un método se exigen ambos.
- Los `AuthenticationSchemes` de la política se autentican: la acción de una página que exige el esquema `Staff` no se ejecuta para un usuario que autenticó el esquema predeterminado.
- Una acción que no declara requisitos queda bajo la `FallbackPolicy` de la app, como un endpoint: una app que define una protege toda acción que no abra con `[AllowAnonymous]`.
- La política se evalúa con la petición como recurso, como la de una página.
- Quien llama sin autenticarse recibe `401 Unauthorized`, quien no cumple la política `403 Forbidden`, y la acción no se ejecuta. La respuesta dice solo "Access denied.": los roles y las políticas que faltaron quedan en el log del servidor.

La página en la que se dibuja un componente no es algo que una petición pueda demostrar, así que una acción no se autoriza por ella: un componente que sirve a una página protegida lleva él mismo el `[Authorize]` de la página, o lo cubre la `FallbackPolicy` de la app. `AddUI` registra los servicios de autorización de ASP.NET Core que esto necesita, y no cambia nada de lo que la app registró.

### 2. Validación del payload

Para prevenir ataques de inyección y el consumo excesivo de recursos:

- **Solo JSON**: un cuerpo de otro content type se rechaza con `415`, antes de leer nada de él.
- **Límite de tamaño**: todo cuerpo se lee a través de un tope, 1 MB salvo que la app diga otro, y uno que lo pase se rechaza con `413`, incluso cuando un middleware anterior ya empezó a leer la petición:

```json
{
  "Eq": {
    "ServerActions": {
      "MaxRequestBodySize": 4194304
    }
  }
}
```

- **Lista blanca de tipos**: la deserialización de argumentos está restringida a tipos conocidos y seguros, lo que previene los ataques de deserialización insegura. Los argumentos mal formados son culpa de quien llama: responden `400` y dejan un aviso en el log, no un error.
- **DataAnnotations**: los atributos de los argumentos se validan antes de que la acción se ejecute, y una violación responde `400` con las rutas y los mensajes de los campos, sin ejecutarla. La forma está en [Server Integration](ServerIntegration-es). No hay forma de desactivarlo: una acción que debe aceptar un modelo inválido recibe un tipo sin los atributos.
- **Archivos**: un `UploadedFile` se vincula al registro de la subida en el servidor solo cuando es un parámetro propio de la acción. Uno dentro de otro valor (un DTO, una lista) se rechaza, porque sería lo que escribió quien llama: recibe el archivo como un parámetro propio.
- **El resultado** se escribe como el tipo que la acción declara: una entidad devuelta donde se declaró un resumen envía los campos del resumen.

### 3. Registro de acciones

Solo se pueden invocar los métodos marcados explícitamente con `[ServerAction]`. No es posible llamar a cualquier método público arbitrario vía API, lo que asegura que la superficie de ataque esté controlada.

El id de una acción es el nombre completo de su componente y el nombre de la acción (`MyApp.Pages.Orders/Export`), escrito por el compilador y registrado por el servidor a partir de la misma declaración, así que dos componentes del mismo nombre nunca comparten un id. Dos métodos bajo un mismo id (dos sobrecargas, o dos `Name` iguales) detienen la app al arrancar, nombrando a ambos. El id de quien llama llega al log en una sola línea, y uno desconocido responde "Action not found." sin repetirlo.

### 4. De dónde vino la petición

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

Una Server Action rechaza una petición que envía la página de otro sitio, antes de leer nada de ella. El navegador dice de dónde vino una petición, y el endpoint responde `403 Forbidden` cuando:

- el `Origin` no es ni el host propio de la aplicación ni un origen que la aplicación permita, el `Origin: null` opaco incluido;
- no hay `Origin`, y `Sec-Fetch-Site` dice `cross-site` o `same-site`.

Una petición sin ninguna de las dos cabeceras no es de un navegador, y corre. El host propio de la aplicación es el `Host` de la petición: detrás de un proxy que lo reescribe, `app.UseForwardedHeaders()` lo restaura a partir de los proxies en los que la aplicación confía, y un `X-Forwarded-Host` en crudo nunca se lee. Se comparan el host y el puerto, no el esquema, y un `Host` sin puerto representa el puerto por defecto del origen, así que una aplicación detrás de un proxy que termina TLS no necesita ningún ajuste.

Una página servida desde otro dominio que sus acciones lista ese origen, en `appsettings.json`:

```json
{
  "Eq": {
    "ServerActions": {
      "AllowedOrigins": [ "https://admin.example.com" ]
    }
  }
}
```

o en `Program.cs`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

Cada origen es `scheme://host[:port]`, sin ruta ni query. Uno que no lo sea detiene la aplicación al arrancar, nombrando el valor.

### 5. El documento de la página

El documento que el servidor envía para una página lleva lo que eligieron las cookies del visitante (tema, densidad, cultura) y, cuando la página se renderiza en el servidor, el estado de la propia página. Tres reglas valen para él, y la app no escribe nada para ninguna:

- **Cada valor se escribe una vez.** El markup renderizado en el servidor, el estado y la configuración del cliente rellenan la plantilla del documento en una sola pasada, así que el texto que escribió un visitante se escribe tal como llegó, aunque parezca uno de los marcadores de la plantilla.
- **Nunca se guarda.** Toda respuesta de la ruta de una página, el documento y el estado que pide una navegación, se envía con `Cache-Control: no-store`, así que ninguna caché del navegador, proxy o CDN guarda la página de un visitante para el siguiente.
- **Sale comprimido solo cuando nada en él es del visitante** (*desde 0.3.0-preview.2*). Una respuesta comprimida que contiene un secreto junto a un texto que otro sitio eligió entrega el secreto por su tamaño (BREACH). El documento de una página y el JSON de una action se comprimen solo para una petición que no lleva nada de lo que un navegador adjunta por su cuenta (una cookie que el SDK no conoce, una cabecera `Authorization`, un certificado de cliente, un usuario que inició sesión), que es una petición que cualquiera podría enviar y leer su respuesta. [ConfigureCompression](ServerIntegration-es#configurecompression) tiene las cookies que el SDK conoce y cómo una app declara las suyas.

### 6. Lo que la página puede ejecutar

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="UseContentSecurityPolicy" src="src/eQuantic.UI.Server" -->

Una Content-Security-Policy le dice al navegador qué scripts, estilos y conexiones puede usar una página, de modo que un script que alguien coló en la página no se ejecuta. Una línea en `Program.cs` activa una política estricta:

```csharp
builder.Services.AddUI(options => options.UseContentSecurityPolicy());
```

La app no escribe política, nonce ni host de script. El SDK los deriva:

- **Un nonce por solicitud.** Cada script y cada estilo que escribe el shell lo lleva, igual que cada estilo que crea el runtime, y `'strict-dynamic'` admite lo que esos scripts cargan. Un atributo `style` se admite por sí solo, ya que no puede ejecutar script. Una app sin la política no recibe ningún nonce, ya que nada lo leería.
- **Lo que necesitan las integraciones.** `UseGtm` declara los hosts de Google por sí mismo.
- **Lo que necesita un ciclo de desarrollo.** Bajo `dotnet watch`, cuyo propio script ningún nonce admite, la política informa y no rechaza nada, y el log de arranque la nombra.
- **Lo que el navegador rechazaría de todos modos.** Un handler inline escrito por la vía de escape (`OnClientClick`, `OnLoad` o una clave `on…` de `CustomAttributes`) hace fallar el build con [EQ2115](Diagnostics-es), en la app y en cada proyecto que referencia.

La app declara solo lo que su propio código necesita, como otro origen al que llama su código o un sitio que puede enmarcar sus páginas, y lo que varía por entorno, como el modo solo de informe en una app en producción primero: [UseContentSecurityPolicy](ServerIntegration-es#usecontentsecuritypolicy) tiene ambos.

La suite de extremo a extremo del repositorio (`tests/e2e/tests/content-security.spec.ts`) carga cada página del sample del dashboard bajo la política aplicada en Chromium, por dirección y por navegación, y falla en la primera violación, nombrando la directiva y lo que rechazó.

## 📡 Protocolo de comunicación

La comunicación se hace vía HTTP POST al endpoint reservado `/api/_equantic/actions`.

- **Payload**: contiene el ID único de la Action y la lista de argumentos serializados.
- **Respuesta**: devuelve el objeto resultado o un error estructurado.
