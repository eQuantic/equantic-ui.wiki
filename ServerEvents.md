# Server events

> 🌐 This page in: English · **[Português](ServerEvents-pt-BR)**

What the server publishes, heard by a component while the person watches: a price that moves, a
message in a room, an order that changed state. The component subscribes to a **typed topic**, any
code on the server publishes to the same topic, and the SDK carries it over one connection per page
and hands the component each payload as the C# type it was.

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="interface IServerEvents" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed record RoomMessage(string Author, string Text, long Sequence);

public static class Topics
{
    public static ServerTopic<RoomMessage> Room(string id) => new($"room:{id}");
}
```

A topic is a value. Its name is the app's own, with no convention imposed, and its type parameter is
the contract: `Subscribe` hands the component an `Action<RoomMessage>`, `PublishAsync` takes a
`RoomMessage`, so a payload of the wrong type is a compile error rather than an `undefined` in the
browser. Declare it once, in the app's C#, and use the same value on both sides.

## Hearing a topic

`IServerEvents` is a [capability](Capabilities), taken through the constructor like
`INetworkStatus`:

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

- **Subscribe in `OnMount`, dispose in `OnUnmount`.** Disposing twice is fine. A page that renders
  on the server subscribes to nothing there: the server's `IServerEvents` never connects, so the
  same component renders, and the browser's subscribes once it hydrates.
- **One connection per page.** The first subscription opens it and the last one closes it, and every
  topic the page holds rides on it, whichever component subscribed.
- **The payload arrives revived.** It is written in the wire format of a Server Action's result and
  revived the same way, so a record, an enum, a `decimal` and a `long` read as they read in C#.
- **A refusal says why.** `onRefused` receives a `ServerTopicRefusal(Topic, Reason)`: `Forbidden`
  (a rule matched and refused this request), `Unknown` (no rule matches the topic), `LimitReached`
  (the page holds as many topics as the server allows) or `Failed` (the server, or the network, did
  not answer). The subscription then receives nothing. Without a handler, the browser's console
  says which topic and why.

### The connection

`Connection` answers where it stands now, as a `ServerConnection(State, LastEventId)`, and
`OnConnectionChanged` hears each change of state: `Connecting`, `Connected`, `Reconnecting`,
`Disconnected`.

When the connection drops (a network that blinked, a server that restarted, a deploy) it is opened
again by itself and every live subscription is bound again. `Connected` is reported once they are
bound, with the id of the last event the page received, so a page that asks the server for what it
missed, through a [Server Action](ServerIntegration), asks when nothing more can be missed in
between. Delivery is at most once; the id is how a page catches up.

## Publishing

```csharp
public sealed class RoomService(IServerEventPublisher events)
{
    public ValueTask PostAsync(string room, RoomMessage message, CancellationToken cancellationToken) =>
        events.PublishAsync(Topics.Room(room), message,
            new ServerEventPublishOptions { Id = message.Sequence.ToString(CultureInfo.InvariantCulture) },
            cancellationToken);
}
```

Any code on the server publishes: a Server Action, a hosted service, the handler of a webhook. The id
is optional and travels as the event's id (`LastEventId` on the page); it cannot hold a line break.
A payload larger than the limit throws where it is published, naming the topic and the setting.

A class in the app's project that only ever runs on the server, a hosted service that publishes
included, is marked `[ServerOnly]`, or the compiler tries to build it for the browser and says so
(EQ2004).

## Who may hear a topic

Nothing is heard until the app says who may hear it:

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember"))
        .Topic("user:{userId}", rule => rule.Authorize(topic =>
            topic.Values["userId"] == topic.HttpContext.User.FindFirstValue(ClaimTypes.NameIdentifier)))));
```

- **Templates are routes.** A topic is matched against each template with ASP.NET Core's route
  syntax, and the template whose literal text fixes more of the topic rules: `room:{roomId}` and
  `room:{roomId}:participant:{participantId}` both match `room:a:participant:7`, and the second
  decides. A topic no template matches is refused as `Unknown`: closed by default.
- **`RequireAuthorization()`** with no policy asks for a signed-in user. With policies, each one runs
  through ASP.NET Core's `IAuthorizationService`, with the topic as its resource: an
  `AuthorizationHandler<TRequirement, ServerTopicContext>` reads the template's values
  (`topic.Values["roomId"]`), the topic's name, the connection's id and the request.
- **`Authorize(…)`** takes a delegate, synchronous or asynchronous, for a check a policy would be
  heavy for.
- **At startup, a rule that says nothing fails**, and so does a constrained parameter
  (`{id:int}`): a constraint would refuse in silence a topic the app wrote itself.
- **The events endpoints admit anonymous requests**, so an app's fallback authorization policy does
  not refuse the connection itself: each topic's rule decides, and a connection carries nothing
  until a topic is bound to it.

## What happens around a subscription

`IServerEventHandler` hears a connection open and close and a topic bound and released, each with
the request at hand and the template's values. Presence, occupancy and audit are built on it:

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

A topic released by the page, and every topic of a connection that ends, is heard as released. A
handler that throws is logged, and the others still hear it.

## Several instances

`IServerEventBackplane` carries each published event to every instance of the app; the default keeps
them in the process, which is all one instance needs. An app that runs several registers its own,
over Redis pub/sub or a service bus, with `UseBackplane<T>()`: it publishes a `ServerEventEnvelope`
(the topic, the payload already written, the id) and hands each one it receives to the instance.

A page binds its topics with requests that name its connection, so behind a load balancer they must
reach the instance that holds its stream: **session affinity**, as SignalR asks. A bind that reaches
another instance is reported as `Failed`, and the browser's console names the cause.

## Limits

Bound from `EQuantic:ServerEvents` in `appsettings.json`, or set with `Configure(…)` on the builder:

| Key | Default | What it bounds |
|---|---|---|
| `HeartbeatInterval` | `00:00:15` | How long a connection stays silent before a heartbeat keeps proxies from closing it |
| `MaxTopicsPerConnection` | `64` | The topics one page may hold at once |
| `MaxPayloadBytes` | `65536` | The size of one payload, checked where it is published |
| `MaxQueuedEventsPerConnection` | `256` | The events waiting for a page that reads slowly; past it the connection closes, and the page connects again |

```json
{
  "EQuantic": {
    "ServerEvents": {
      "MaxTopicsPerConnection": 16
    }
  }
}
```

## On the wire

- `GET /_equantic/events` is a Server-Sent Events stream: its first event hands the page its
  connection's id, each payload is a `message` event carrying `{ "topic", "payload" }`, and a
  comment line is the heartbeat. It is never cached, never compressed, and asks a reverse proxy not
  to buffer it (`X-Accel-Buffering: no`).
- `POST /_equantic/events/{connection}/subscribe` and `…/release`, with `{ "topic": "…" }`, bind and
  release a topic: `204` when done, `403` with the reason, `404` for a connection the server does not
  know. Nothing a page sends publishes; the way from the page to the server is a Server Action.
- Over HTTP/1.1 a browser opens six connections per origin, and each tab holds one stream. HTTP/2,
  Kestrel's default over TLS, carries them all on one.
- When the app stops, every stream ends, and each page connects again: to this instance once it is
  back, or to another one in a rolling deploy.
- The client is part of the runtime the app already serves. No script comes from anywhere else.

## Not here yet

A Server Action that streams (`IAsyncEnumerable<T>`), presence as a feature of its own, replay from
the last event's id, a WebSocket transport, a Redis backplane package, and the realization on
[Photon](Photon). See the [Roadmap](Roadmap).
