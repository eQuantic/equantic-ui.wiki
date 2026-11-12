# Eventos de servidor

> 🌐 Esta página en: [English](ServerEvents) · [Português](ServerEvents-pt-BR) · **Español** · [Français](ServerEvents-fr) · [Deutsch](ServerEvents-de)

Lo que el servidor publica, oído por un componente mientras la persona mira: un precio que se mueve,
un mensaje en una sala, un pedido que cambió de estado. El componente se suscribe a un **topic
tipado**, cualquier código en el servidor publica al mismo topic, y el SDK lo lleva por una conexión
por página y entrega al componente cada carga como el tipo de C# que era.

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="interface IServerEvents" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed record RoomMessage(string Author, string Text, long Sequence);

public static class Topics
{
    public static ServerTopic<RoomMessage> Room(string id) => new($"room:{id}");
}
```

Un topic es un valor. Su nombre es el propio de la app, sin convención impuesta, y su parámetro de
tipo es el contrato: `Subscribe` entrega al componente un `Action<RoomMessage>`, `PublishAsync` toma
un `RoomMessage`, así que una carga del tipo equivocado es un error de compilación en vez de un
`undefined` en el navegador. Declárelo una vez, en el C# de la app, y use el mismo valor en los dos
lados.

Construya un topic donde su tipo de carga sea concreto, como arriba. Un topic construido donde ese
tipo es un parámetro de tipo, en un ayudante como `static ServerTopic<T> Topic<T>(string name)`,
rompe la compilación con [EQ2013](Diagnostics): JavaScript borra el tipo ahí, y el topic no podría
revivir lo que recibe. Un topic que la página recibe del servidor, el resultado de una Server Action
o el estado de una página, conserva el tipo de su carga.

## Oír un topic

`IServerEvents` es una [capacidad](Capabilities), tomada por el constructor como `INetworkStatus`:

```csharp
public sealed class RoomScreen(IServerEvents? events) : StatefulComponent
{
    private readonly List<RoomMessage> _messages = [];
    private IDisposable? _room;
    private IDisposable? _connection;
    private ServerConnectionState _state;
    private bool _refused;

    protected override void OnMount()
    {
        _room = events?.Subscribe(Topics.Room("lobby"),
            message => SetState(() => _messages.Add(message)),
            refusal => SetState(() => _refused = true));
        _connection = events?.OnConnectionChanged(connection => SetState(() => _state = connection.State));
    }

    protected override void OnUnmount()
    {
        _room?.Dispose();
        _connection?.Dispose();
    }

    public override VisualNode Build(ComponentContext context) => _refused
        ? Text("This room is not open to you.", TypeRole.BodyM)
        : Column(gap: Space.S2, children: [
            Text(_state == ServerConnectionState.Connected ? "Live" : "Catching up", TypeRole.Caption),
            .. _messages.Select(message => Text(message.Text, TypeRole.BodyM)),
        ]);
}
```

- **Suscríbase en `OnMount`, libere en `OnUnmount`.** Liberar dos veces está bien. Una página que se
  renderiza en el servidor no se suscribe a nada allí: el `IServerEvents` del servidor nunca se
  conecta, así que el mismo componente se renderiza, y el del navegador se suscribe en cuanto hidrata.
- **Una conexión por página.** La primera suscripción la abre y la última la cierra, y todo topic que
  la página tiene viaja en ella, sea cual sea el componente que se suscribió.
- **La carga llega revivida.** Se escribe en el formato de cable del resultado de una Server Action y
  se revive del mismo modo, así que un record, un enum, un `decimal` y un `long` se leen como se leen
  en C#, y también el argumento de tipo de un record genérico (el `Value` de `Box<long>` llega como un
  `long`).
- **Un rechazo dice por qué.** `onRefused` recibe un `ServerTopicRefusal(Topic, Reason)`: `Forbidden`
  (una regla coincidió y rechazó esta petición), `Unknown` (ninguna regla coincide con el topic),
  `LimitReached` (la página tiene tantos topics como el servidor permite) o `Failed` (el servidor, o
  la red, no respondió, preguntado cuatro veces). La suscripción entonces no recibe nada. Sin
  manejador, la consola del navegador dice qué topic y por qué.

### La conexión

`Connection` responde dónde está ahora, como un `ServerConnection(State, LastEventId)`, y
`OnConnectionChanged` oye cada cambio de estado: `Connecting`, `Connected`, `Reconnecting`,
`Disconnected`.

Cuando la conexión se cae (una red que parpadeó, un servidor que reinició, un despliegue) se abre de
nuevo por sí sola y toda suscripción viva se vuelve a enlazar. `Connected` se reporta una vez que
están enlazadas, con el id del último evento que la página recibió, así que una página que pide al
servidor lo que se perdió, por una [Server Action](ServerIntegration), pregunta cuando nada más puede
perderse entremedias. La entrega es a lo más una vez; el id es cómo una página se pone al día.

Un enlace por el que el servidor no puede responder se pregunta de nuevo antes de decírselo a la
página: un flujo que acaba de terminar le es desconocido al servidor un momento antes de que el
navegador lo vea terminar, y un proxy responde por una instancia que un despliegue se está llevando.
La página pregunta de nuevo tras medio segundo, un segundo y dos segundos, en la conexión que tenga
entonces, y solo una cuarta pérdida seguida rechaza el topic. Una liberación que queda sin respuesta
se pregunta de nuevo del mismo modo, y en la última pérdida la página abre su flujo otra vez, lo cual
libera todo lo que el viejo tenía. Cada petición tiene diez segundos, su respuesta incluida, y
termina de inmediato cuando su flujo se cae. Un enlace que quedó sin respuesta puede haber enlazado
el topic de todos modos, así que la página libera también ese cuando lo suelta.

## Publicar

```csharp
public sealed class RoomService(IServerEventPublisher events)
{
    public ValueTask PostAsync(string room, RoomMessage message, CancellationToken cancellationToken) =>
        events.PublishAsync(Topics.Room(room), message,
            new ServerEventPublishOptions { Id = message.Sequence.ToString(CultureInfo.InvariantCulture) },
            cancellationToken);
}
```

Cualquier código en el servidor publica: una Server Action, un servicio hospedado, el manejador de un
webhook. El id es opcional y viaja como el id del evento (`LastEventId` en la página); no puede
contener un salto de línea. Una carga más grande que el límite lanza donde se publica, nombrando el
topic y el ajuste.

Una clase en el proyecto de la app que solo corre en el servidor, incluido un servicio hospedado que
publica, se marca `[ServerOnly]`, o el compilador intenta construirla para el navegador y lo dice
(EQ2004).

## Quién puede oír un topic

Nada se oye hasta que la app dice quién puede oírlo:

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember"))
        .Topic("user:{userId}", rule => rule.Authorize(topic =>
            topic.Values["userId"] == topic.HttpContext.User.FindFirstValue(ClaimTypes.NameIdentifier)))));
```

- **Las plantillas son rutas.** Un topic se compara con cada plantilla con la sintaxis de rutas de
  ASP.NET Core, y manda la plantilla cuyo texto literal fija más del topic: `room:{roomId}` y
  `room:{roomId}:participant:{participantId}` coinciden los dos con `room:a:participant:7`, y decide
  la segunda. Las plantillas que fijan lo mismo mandan todas, y cada una debe permitir la
  suscripción. El valor por defecto de un parámetro rellena un topic que lo omite:
  `room/{roomId=lobby}` coincide con `room`. Un topic con el que ninguna plantilla coincide se rechaza
  como `Unknown`: cerrado por defecto.
- **`RequireAuthorization()`** sin política pide la política por defecto de la app, un usuario
  autenticado salvo que la app lo haya cambiado. Con políticas, se evalúan como el middleware de
  autorización de ASP.NET Core evalúa las de un endpoint: combinadas, autenticados primero sus
  esquemas de autenticación, así que una política restringida a un token bearer solo la cumple el
  usuario de ese token, nunca el de la cookie. El topic es su recurso: un
  `AuthorizationHandler<TRequirement, ServerTopicContext>` lee los valores de la plantilla
  (`topic.Values["roomId"]`), el nombre del topic, el id de la conexión y la petición.
- **`Authorize(…)`** toma un delegado, sincrónico o asincrónico, para una comprobación para la que una
  política sería pesada.
- **Al arrancar, una regla que no dice nada falla**, y también un parámetro con restricción
  (`{id:int}`): una restricción rechazaría en silencio un topic que la app escribió ella misma.
- **Los endpoints de eventos admiten peticiones anónimas**, así que la política de autorización de
  reserva de una app no rechaza la conexión misma: decide la regla de cada topic, y una conexión no
  lleva nada hasta que se le enlaza un topic.
- **`UseServerEvents` puede llamarse más de una vez.** Una biblioteca y la app pueden declarar cada
  una sus topics: toda llamada se suma a una configuración, servida por un solo conjunto de
  endpoints. Un topic que las dos declaran lo rigen las dos, permitiéndolo cada regla o no, así que la
  app aprieta un topic que una biblioteca declaró, y nada lo afloja.
- **Una app que nunca llama a `UseServerEvents` se lo dice a sus páginas.** Una suscripción allí se
  rechaza de inmediato como `Unknown`, y la consola del navegador nombra `UseServerEvents`, en vez de
  que la página abra un flujo que nada responde.

## Qué ocurre alrededor de una suscripción

`IServerEventHandler` oye una conexión abrirse y cerrarse y un topic enlazarse y liberarse, cada uno
con la petición a mano y los valores de la plantilla. Presencia, ocupación y auditoría se construyen
sobre él:

```csharp
public sealed class RoomPresence(IRoomRegistry rooms) : IServerEventHandler
{
    public ValueTask OnSubscribedAsync(ServerTopicContext topic) =>
        rooms.JoinAsync(topic.Values["roomId"]!, topic.ConnectionId);

    public ValueTask OnReleasedAsync(ServerTopicContext topic) =>
        rooms.LeaveAsync(topic.Values["roomId"]!, topic.ConnectionId);
}

// …
.UseServerEvents(events => events
    .Topic("room:{roomId}", rule => rule.RequireAuthorization())
    .AddHandler<RoomPresence>())
```

Un topic liberado por la página, y todo topic de una conexión que termina, se oye como liberado. Un
manejador que lanza se registra, y los demás lo oyen igual. Los manejadores de una conexión oyen sus
transiciones en orden: una entrada que todavía se está esperando cuando el flujo se cierra se oye
antes de la liberación de ese topic y de la desconexión, así que un manejador que nunca retorna
retiene el cierre de su conexión.

## Varias instancias

`IServerEventBackplane` lleva cada evento publicado a toda instancia de la app; el de por defecto los
mantiene en el proceso, que es todo lo que una instancia necesita. Una app que corre varias registra
el suyo, sobre pub/sub de Redis o un bus de servicio, con `UseBackplane<T>()`: publica un
`ServerEventEnvelope` (el topic, la carga ya escrita, el id) y entrega a la instancia cada uno que
recibe.

Una página enlaza sus topics con peticiones que nombran su conexión, así que detrás de un balanceador
de carga deben llegar a la instancia que tiene su flujo: **afinidad de sesión**, como pide SignalR. Un
enlace que sigue llegando a otra instancia se reporta como `Failed` tras cuatro intentos, y la consola
del navegador nombra la causa.

## Límites

Enlazados desde `EQuantic:ServerEvents` en `appsettings.json`, o fijados con `Configure(…)` en el
builder:

| Clave | Por defecto | Qué acota |
|---|---|---|
| `HeartbeatInterval` | `00:00:15` | Cuánto tiempo una conexión queda en silencio antes de que un latido evite que los proxies la cierren |
| `MaxTopicsPerConnection` | `64` | Los topics que una página puede tener a la vez |
| `MaxPayloadBytes` | `65536` | El tamaño de una carga, comprobado donde se publica |
| `MaxQueuedEventsPerConnection` | `256` | Los eventos esperando a una página que lee despacio; pasado eso la conexión se cierra, y la página se conecta de nuevo |
| `MaxConnections` | `10000` | Los streams que una instancia mantiene a la vez; uno más recibe 503 y la página lo intenta de nuevo |
| `MaxConnectionLifetime` | `00:30:00` | Cuánto vive un stream; la página se conecta de nuevo y vincula de nuevo sus topics, cada uno autorizado como esté entonces |

```json
{
  "EQuantic": {
    "ServerEvents": {
      "MaxTopicsPerConnection": 16
    }
  }
}
```

Un valor con el que las conexiones no pueden funcionar, un latido de cero o menos o un límite por
debajo de uno, impide que la app arranque, y el error nombra la clave y el valor que recibió.

Un stream, una vinculación y una liberación solo se aceptan desde las páginas de la propia app y desde
los orígenes que permite en `EQuantic:ServerActions:AllowedOrigins`, la regla que aplican las Server
Actions y las subidas. Un límite por cliente le toca a la app, con el rate limiter de ASP.NET Core:
`ConfigureEndpoints(…)` en el builder añade `RequireRateLimiting`, `RequireCors` o cualquier otra
convención a los tres endpoints. Lo que entrega un backplane solo se escribe a una página cuando es un
evento que el publisher podría haber enviado.

## En el cable

- `GET /_equantic/events` es un flujo de Server-Sent Events: su primer evento entrega a la página el
  id de su conexión, cada carga es un evento `message` que lleva `{ "topic", "payload" }`, y una línea
  de comentario es el latido. Nunca se cachea, nunca se comprime, y pide a un proxy inverso que no lo
  almacene en búfer (`X-Accel-Buffering: no`).
- `POST /_equantic/events/{connection}/subscribe` y `…/release`, con `{ "topic": "…" }`, enlazan y
  liberan un topic: `204` cuando está hecho, `403` con la razón, `404` para una conexión que el
  servidor no conoce. Nada que una página envíe publica; el camino de la página al servidor es una
  Server Action.
- Su cuerpo debe ser JSON (`415` si no) de a lo más 8 KB (`413`). Un topic se autoriza como la
  petición que lo enlaza, cookies incluidas, así que un cuerpo que otro sitio pudiera enviar, el de un
  formulario o el de un fetch `no-cors`, dejaría a ese sitio enlazar los topics de sus visitantes a un
  flujo que él abrió; uno de JSON desde otro origen necesita el preflight del navegador, que la
  política de CORS de la app rechaza.
- Sobre HTTP/1.1 un navegador abre seis conexiones por origen, y cada pestaña tiene un flujo. HTTP/2,
  el de por defecto de Kestrel sobre TLS, los lleva todos en una.
- Cuando la app se detiene, todo flujo termina, y cada página se conecta de nuevo: a esta instancia en
  cuanto vuelve, o a otra en un despliegue progresivo.
- El cliente es parte del runtime que la app ya sirve. Ningún script viene de ningún otro lugar.

## Todavía no está aquí

Una Server Action que transmite (`IAsyncEnumerable<T>`), la presencia como característica propia, la
repetición desde el id del último evento, un transporte WebSocket, un paquete de backplane de Redis,
y la realización en [Photon](Photon). Ver la [Hoja de ruta](Roadmap).
