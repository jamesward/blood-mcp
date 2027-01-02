# blood-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) server and client library for
[Blood](https://github.com/anomalyco/blood). It implements the
[2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) and
[2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) revisions, over stdio
and Streamable HTTP, the Tasks, Skills and MCP Apps extensions, and authorization on both sides.

> Blood is pre-alpha, and so is this library.

Blood ships the sans-I/O core of MCP, `pkg/mcp` (a server session for one client, and
`mcp.client`, `mcp.events`, `mcp.http`, `mcp.oauth`, `mcp.skills` and `mcp.tasks`). This package,
`mcpx`, adds what those leave out, on top of them and of `pkg/jsonrpc`:

- Streamable HTTP, sessions, and many clients at once.
- Tools, resources and prompts as layers, and `@derive(mcpx.ToolService)`.
- Asking the client for input, on both revisions; subscriptions; completions.
- Authorization, a client, and the Tasks, Skills, MCP Apps and Events extensions.

A name that starts with `mcp.` or `jsonrpc.` is Blood's: `mcp.Implementation`, `mcp.Prompt`,
`mcp.Resource.Template`, `mcp.Tool.Annotations`, `mcp.LogLevel`, `mcp.Version`,
`mcp.SubscriptionFilter`, `mcp.events.DeliveryMode` and `jsonrpc.RpcError`; webhook receivers
check deliveries with `mcp.events.verify_webhook`. A server that only needs tools over stdio for one client can use
`pkg/mcp` alone. The types with a `_meta` (`mcpx.Tool`, `mcpx.Resource`, results and their
contents) are this package's, because the extensions put their data there.

One server answers both revisions on the same endpoint, and the client negotiates whichever
the server speaks. What the official conformance kit (`@modelcontextprotocol/conformance`)
says, with no expected failures:

| Kit | Graded | Result |
|---|---|---|
| 0.1.16 | Every 2025-11-25 server scenario, then `server-sse-polling` | All pass |
| 0.2.0-alpha.12 | `--requirements 2026-07-28` (every scenario the revision requires) | All pass |
| 0.2.0-alpha.12 | The Tasks scenarios (`tasks-*`) on 2026-07-28 | All pass |
| 0.2.0-alpha.12 | The Skills server scenarios (`sep-2640-skills-*`) on both revisions | All pass |
| 0.2.0-alpha.12 | The client scenarios on every revision they're listed for, authorization and Skills included | All pass |

The official SDKs interoperate both ways, their clients against this server and this client
against their servers: the Python SDK (`mcp` 1.30.0) on 2025-11-25, and the TypeScript SDK v2
(`@modelcontextprotocol/client` and `/server` 2.6.0) on both revisions, multi-round input
and Skills included: its skills client verifies every file this server publishes, and this
client loads and verifies its skill catalog. An MCP Apps host built on it
(`@modelcontextprotocol/ext-apps` 2.2.0) reads this server's views and checks their metadata
with the extension's own schemas. All of this runs
inside `blood test`; see [Testing](#testing).

## A server

A server is a set of layers: one each for `mcpx.Tools`, `mcpx.Resources`, `mcpx.Prompts` and
`mcpx.Completions`, plus `mcpx.Sessions.Memory` for session state. A feature you don't offer
gets its `.None` layer. The server advertises a capability when its list isn't empty.

The easiest way to get the `mcpx.Tools` layer is to derive it from a service:

```blood
@derive(mcpx.ToolService)
pub shareable service readme.Greeter {
    /// Says hello.
    fn greet(name: str, excited: Option<bool>) -> str fails { mcpx.ToolError };
}

pub layer readme.Greeter.Live: readme.Greeter {
    fn greet(name: str, excited: Option<bool>) -> str fails { mcpx.ToolError } {
        if name.is_empty() { fail mcpx.ToolError { message: "name is empty" } }
        if excited ?? false { "Hello, ${name}!" } else { "Hello, ${name}." }
    }
}

pub fn main() -> u8 {
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, mcpx.Sessions.Memory, readme.Greeter.Live, readme.Greeter.Tools, mcpx.Resources.None, mcpx.Prompts.None, mcpx.Completions.None, mcpx.Events.None, mcpx.Webhooks.None } {
        mcpx.serve_stdio(mcpx.Server { info: mcp.Implementation { name: "greeter", version: "1.0.0" } }, 4)
    }
    0
}
```

`@derive(mcpx.ToolService)` writes `layer readme.Greeter.Tools: mcpx.Tools needs { readme.Greeter }`.
The service stays an ordinary Blood service: other code calls it directly, and a test can
provide a different layer for it. Each operation becomes a tool:

- **Name and description:** the operation's name and its doc comment.
- **Input schema:** built from the parameters' types:

  | Blood type | JSON Schema |
  |---|---|
  | `str` | `string` |
  | `bool` | `boolean` |
  | unsigned integers | `integer` with `minimum: 0` |
  | signed integers | `integer` |
  | `f32`, `f64` | `number` |
  | `Vec<T>` | `array` of `T` |
  | `Map<str, V>` | `object` whose values are `V` |
  | `std.json.Value` | any value |
  | a struct | `object` with one property per public field |
  | an enum without fields | `string` with an `enum` of the variant names |

  An `Option<T>` parameter or field is optional and also accepts `null`; everything else is
  required. A parameter of type `mcpx.Ctx` isn't an argument: it receives the request's context
  (see [While a request runs](#while-a-request-runs)).
- **Arguments:** each one decodes with `std.Json`. A missing or mistyped argument is an
  `INVALID_PARAMS` protocol error, and so is an unknown tool name.
- **Result:** depends on the return type:

  | Return type | Result |
  |---|---|
  | `str` | Text content |
  | `mcpx.CallToolResult` | Returned as is |
  | `()` | An empty result |
  | a struct | `structuredContent`, an `outputSchema` from the struct, and the same JSON as text |
  | any other `std.Json` type | Its JSON as text |

- **Failures:** an operation may fail only `mcpx.ToolError` (the tool ran and failed; the client
  gets `isError: true` and the message) and `jsonrpc.RpcError` (a protocol error). The deriver
  refuses any other failure type.

A struct field's doc comment becomes its `description`. The deriver can't read
`@std.Json(rename: ...)` and `rename_all`, so a schema names fields as they're declared, and a
type that renames its keys gets a schema that doesn't match its JSON. Enums whose variants
carry fields have no schema and are refused. When you need any of these, write the
`mcpx.Tools` layer by hand.

### Writing the tools layer by hand

A hand-written `mcpx.Tools` layer controls the schemas and the dispatch:

```blood
@derive(std.Json, std.JsonSchema)
priv struct GreetArgs {
    /// Who to greet.
    name: str
}

priv layer GreeterTools: mcpx.Tools {
    fn list() -> Vec<mcpx.Tool> {
        [mcpx.Tool {
            name: "greet",
            description: .Some("Says hello"),
            input_schema: GreetArgs.json_schema().encode(),
        }]
    }
    fn call(_ctx: mcpx.Ctx, name: str, args: std.json.Value) -> mcpx.CallToolResult fails { mcpx.ToolError, jsonrpc.RpcError } {
        match name {
            "greet" => {
                let a = mcpx.decode_args<GreetArgs>(args)?
                if a.name.is_empty() { fail mcpx.ToolError { message: "name is empty" } }
                mcpx.CallToolResult.text("Hello, ${a.name}!")
            },
            _ => fail mcpx.not_found("tool ${name}"),
        }
    }
}
```

The standard library's `@derive(std.JsonSchema)` writes `GreetArgs.json_schema()` from the
struct, with the doc comments as descriptions, so the schema the client sees and the struct
`mcpx.decode_args<GreetArgs>` decodes can't drift apart. `mcpx.decode_args<T>` fails with
`INVALID_PARAMS` when the arguments don't decode as `T`.

## Streamable HTTP

```blood
let listener = mcpx.listen_local(3000)?
mcpx.serve_http(server, mcpx.HttpConfig {}, listener)
```

`serve_http` runs until its task scope is cancelled. `config.reactors` threads (pkg/http's
reactors, default 1) hold the connections, up to `max_connections`, and write the responses.
Each takes new connections from the listener and has its own share of the `config.workers`
workers (default 16) that run handlers. An open SSE stream holds no worker once its handler has
returned. Notifications and client responses get `202 Accepted`. Otherwise, on 2025-11-25:

- A `tools/call`, `prompts/get` or `resources/read` gets an SSE stream. The stream starts with
  a priming event (an id and a `retry`), carries the handler's messages, and ends with the
  response. Other requests get a JSON response.
- `initialize` creates a session and returns its id in `Mcp-Session-Id`. Later requests
  without a session id get `400`, and an unknown session gets `404`. A session ends when it's
  been idle too long or when too many others are open (`HttpConfig.sessions`); its client then
  gets `404` and, as the spec requires, starts a new session with `initialize`.
- `GET` opens the session's standalone SSE stream. With `Last-Event-ID`, it resumes a stream
  instead and replays what the client missed.
- `DELETE` ends the session.
- An unsupported `MCP-Protocol-Version` gets `400`.

On 2026-07-28:

- A request gets a JSON response, unless it's a `tools/call`, `prompts/get` or
  `resources/read` that asked for progress (a `progressToken`) or log messages (a log level in
  its `_meta`). Those get an SSE stream without event ids, ending with the response.
- `subscriptions/listen` gets an SSE stream that stays open until the client closes it.
- A header that doesn't match the body, or an unsupported version, gets `400`; an unknown
  method gets `404`.

| `HttpConfig` field | Default | Meaning |
|---|---|---|
| `path` | `"/mcp"` | The MCP endpoint. |
| `workers` | `16` | Handlers running at once. Streams whose handler returned (standalone `GET`, `subscriptions/listen`, `events/stream`, resumed streams) don't count. |
| `allowed_hosts` | `[]` | Hosts the `Host` and `Origin` headers may name. Empty allows only `localhost`, `127.0.0.1` and `[::1]`; `"*"` allows any, for a public server. |
| `idle_ms` | `30000` | How long an idle keep-alive connection stays open. |
| `request_ms` | `10000` | The longest pause between a request's bytes once it has begun to arrive. The whole request must arrive within `idle_ms`. |
| `reactors` | `1` | Threads that hold connections and write responses, each with its share of `workers` and `max_connections`. |
| `max_connections` | `4096` | Connections open at once, idle ones included. Past it, new connections wait in the listen backlog. |
| `max_body` | 4 MiB | The largest request body. Answers have no limit. |
| `retry_ms` | `500` | The `retry` a stream asks clients to wait before reconnecting. |
| `keep_alive_ms` | `15000` | How long an SSE stream goes without a byte before the server sends a comment. A client that closed its connection cleanly is noticed only when a write fails, so within about this long (see [Cancellation](#cancellation)). A 2026-07-28 `tools/call`, `prompts/get` or `resources/read` that would answer with JSON and hasn't by then answers on an SSE stream instead. `0` sends none. |
| `more_paths` | `[]` | More endpoint paths or patterns (see [Many endpoints](#many-endpoints-from-one-process)). |
| `on_tie` | `.Mcp` | Who answers a `GET` of `path` that the site has a route for too, when its `Accept` ranks `text/event-stream` as high as anything else (see [Mounting](#mounting-in-a-sites-own-routes)). |
| `sessions` | `SessionLimits {}` | How many 2025-11-25 sessions there may be, what each holds, and how long they and their streams last (below). |
| `trusted_proxies` | `0` | How many proxies in front of the server append to `X-Forwarded-For`. The client's IP address is the entry this many from the end, and tells anonymous clients apart (see [Who the client is](#who-the-client-is)). `0` ignores the header, which a client could otherwise write to pass as anyone. Behind Heroku's router, `1`. |
| `max_streams_per_client` | `64` | `events/stream` and `subscriptions/listen` streams one identified client holds open at once. Past it, a stream request gets `-32025` (`ResourceExhausted`, limit `streamsPerClient`). |
| `max_queued_jobs` | `1024` | Handlers that may wait for a free runner, beyond the `workers` running. Past it, a request that needs one (a 2025-11-25 `tools/call`, `prompts/get` or `resources/read`, a 2026-07-28 one, an `events/stream`) gets `503` with `Retry-After: 1`, and nothing of it is kept. |

`sessions` bounds the memory that clients can make the server hold. `0` turns a limit off.

| `SessionLimits` field | Default | Meaning |
|---|---|---|
| `max_sessions` | `1000` | Sessions open at once. An `initialize` past it ends the session its own client (see [Who the client is](#who-the-client-is)) used least recently, preferring one with no open stream and no running request. When that client holds none, it gets `503` with `Retry-After: 1`, and no other client's session ends. Clients nothing identifies all share one key, so they still push out each other's sessions. An `initialize` that fails starts no session. |
| `max_sessions_each` | `0` | Sessions one client holds at once; `0` is no limit. An `initialize` past it ends that client's session used least recently, as past `max_sessions`, so that one client can't hold every session and leave the others a `503`. A public server sets it. |
| `idle_ms` | `1800000` | How long a session lasts with no request, no open stream and no running request. |
| `max_session_bytes` | 64 KiB | What one session keeps from its client: its capabilities, `clientInfo.name` and `User-Agent`, the URIs it subscribed to, and the ids of requests it cancelled. An `initialize` or `resources/subscribe` that doesn't fit gets `-32602`; the oldest cancellations are forgotten. |
| `resume_ms` | `60000` | How long a request's stream waits for a `Last-Event-ID` resume once its connection has ended. Then it's dropped, and a resume gets `404`. |
| `max_backlog_bytes` | 16 MiB | The messages kept for resumes, across all sessions' streams. A stream whose next message doesn't fit still gets its messages while connected, but keeps none: it can't be resumed. |
| `max_streams` | `32` | Streams one session holds at once: its requests' SSE streams, those waiting for a resume included, and its standalone `GET` streams. Past it, a request that would open one gets `429` with `-32025` (`ResourceExhausted`, limit `streamsPerSession`). |

```blood
let config = mcpx.HttpConfig { sessions: mcpx.SessionLimits { max_sessions: 200, idle_ms: 600_000 } }
mcpx.serve_http(server, config, listener)
```

A client's responses to the server's requests are kept only while the server waits for them.

### Who the client is

Each request has a client key, for limits per client: `ctx.client` in a handler, and
`EventRequest.client` in an Events check (`mcpx.client_key` makes it). It is, in this order:

- the authenticated principal: `<issuer>|sub|<subject>`, or `<issuer>|client|<client id>`;
- the client's IP address, `ip:<address>`, when `trusted_proxies` says which `X-Forwarded-For`
  entry to believe;
- the 2025-11-25 session, `session:<id>`;
- else `mcpx.ANONYMOUS_CLIENT` (`"anonymous"`), which every client nothing identifies shares.

pkg/http doesn't tell a handler the address a connection came from, so without a trusted proxy
an anonymous 2026-07-28 client is `"anonymous"`. Limits per client (`max_streams_per_client`,
`WebhookConfig.max_per_client`) don't apply to that shared key; `mcpx.client_identified(key)`
says whether one does. A tool that limits its own callers can key a `ratelimit.KeyedLimiter` on
`ctx.client` the same way.

`listen_local` binds `127.0.0.1` only. A request whose `Host` or `Origin` names a host not in
`allowed_hosts` gets `403`, which protects a local server from DNS rebinding.

### Mounting in a site's own routes

A server that's part of a larger site writes its routes with pkg/http, typically as a
`@derive(http.Api)` service, and serves with `mcpx.serve_http_with(server, config, auth,
listener)`. MCP's routes are added to the site's `http.Exchange`. pkg/http's `Exchange`
belongs to one reactor thread, so the site provides it in an `mcpx.Routes` layer, whose `serve`
runs on each reactor and calls `mcpx.serve_reactor(r)`:

```blood
@derive(http.Api)
pub service readme.Site {
    @http.get(path: "/health")
    fn health() -> str

    @http.get(path: "/")
    fn home() -> http.Response
}

priv layer SiteLive: readme.Site {
    fn health() -> str { "ok" }
    fn home() -> http.Response {
        http.Response { status: 200u16, content_type: "text/html; charset=utf-8", headers: "", body: http.Body.Text("<h1>A server</h1>") }
    }
}

priv layer SiteRoutes: mcpx.Routes needs { mcpx.Features, mcpx.TokenVerifier, std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Random, std.tasks.Tasks } {
    fn serve(r: mcpx.Reactor) {
        provide { SiteLive, readme.Site.Http.App, http.Exchange.FromApp, http.WorkerHandler.None } { mcpx.serve_reactor(r) }
    }
}

provide { SiteRoutes } {
    mcpx.serve_http_with(server, mcpx.HttpConfig { path: "/", reactors: 2 }, .None, listener)
}
```

- MCP takes `POST`, `GET` and `DELETE` on `config.path` (and with `auth`, the Protected
  Resource Metadata paths). Every other request is the site's.
- `config.path` may be a path the site has a `GET` or `DELETE` route on, such as `/` with a page
  about the server. Then the two share it. A `GET` is MCP's when its `Accept` names
  `text/event-stream` and ranks it at least as high as anything else it lists (`q` values
  count; `config.on_tie`, `.Mcp` by default, settles a tie). So a browser's
  `text/html,*/*;q=0.8` gets the page, and an MCP client's `text/event-stream` gets the stream.
  A `DELETE` is MCP's when it has an `Mcp-Session-Id`. A shared route keeps the site's body plan.
- A site route on MCP's `POST` is a `RouteConflict`, and `serve_http_with` returns at once.
  `mcpx.try_serve_http_with` fails with an `mcpx.ServeError` that says why serving ended by itself:
  the routes conflict, the listener failed, or `workers` is more than pkg/http allows.

  ```blood
  try {
      mcpx.try_serve_http_with(server, config, .None, listener)?
  } catch {
      e => std.sys.Stdio.eprintln("can't serve: ${std.text.show(e)}"),
  }
  ```
- The site's `check_head` sees every request, MCP's included, so an `Exchange` wrapper
  (`layer Log: http.Exchange needs { http.Exchange } { ... .. }`) can log or refuse them.
- MCP's `GET` and `DELETE` are answered on the reactor thread (on a worker with `auth`, since
  checking a token may block), and so are the site's routes unless they ask for
  `body_plan: .Worker`. Those run on the `http.WorkerHandler` provided.

### Many endpoints from one process

`config.path` (and each of `config.more_paths`) may be a pkg/http route pattern, such as
`/{owner}/{repo}` or `/docs/*rest`. An `mcpx.Servers` layer then chooses the `mcpx.Server` that
answers each `POST` from its path and headers, and the site's `mcpx.Routes` layer calls
`mcpx.serve_reactor_for(r)` instead of `mcpx.serve_reactor(r)`:

```blood
priv layer Teams: mcpx.Servers {
    fn server(base: mcpx.Server, req: mcpx.ServerRequest) -> mcpx.Server fails { mcpx.Refusal } {
        if req.path != "/teams/red" { fail mcpx.Refusal { status: 404, message: "no such team" } }
        mcpx.Server { instructions: "Red team's server", ..base.clone() }
    }
}
```

- `base` is the server given to `serve_http_with`. `server` runs on a worker for every message,
  so it may block; cache what is slow to find.
- An `mcpx.Refusal` is answered with its HTTP status and a JSON-RPC error.
- Only the server varies (its info, instructions, skills and settings). The feature layers and
  the sessions are shared by every endpoint, so a 2025-11-25 session opened at one path is
  accepted at another. Set `endpoint` on the server to tell the layers which one answers:
  handlers see it as `ctx.endpoint`.
- The server is a value, and `server` makes one per message: keep large parts, such as skills'
  bytes, out of it (see [Skills](#skills)).

## While a request runs

Each handler gets an `mcpx.Ctx`. Pass it on to send messages on the request's stream. The layer
then `needs { mcpx.Sessions }` (and `std.sys.Clock` for the ones that wait).

| Call | What it sends |
|---|---|
| `mcpx.log(ctx, .Info, "text")` | `notifications/message`, unless the client's `logging/setLevel` filters it out |
| `mcpx.progress(ctx, done, total, "text")` | `notifications/progress`, only when the request carried a `progressToken` |
| `mcpx.sample_text(ctx, prompt, max_tokens)` | `sampling/createMessage`, then waits for the reply's text |
| `mcpx.elicit(ctx, message, schema)` | `elicitation/create`, then waits for `mcpx.Elicited { action, content }` |
| `mcpx.request(ctx, method, params, timeout_ms)` | Any request to the client, then waits for its result |
| `mcpx.close_connection(ctx)` | Closes the HTTP connection without ending the stream (SEP-1699). The client reconnects with `Last-Event-ID`. |
| `mcpx.resource_updated(uri)` | `notifications/resources/updated` to subscribed 2025-11-25 sessions and 2026-07-28 listen streams |
| `mcpx.cancelled(ctx)` | Nothing: answers whether the client cancelled the request (see [Cancellation](#cancellation)) |

`ctx.http_request_id` is the HTTP request's `X-Request-ID` when it has the form Heroku's router
passes on (20 to 200 ASCII letters, digits and `+/=-`, see `mcpx.request_id_of`), else `""`
(always on stdio). Log it as `request_id` to join a handler's lines to the router's; it stays
on the `Ctx` of a call that runs as a task. Events checks get it as
`mcpx.EventRequest.http_request_id` for `events/poll`, `events/stream` and the first read of
`events/subscribe` (not for later webhook checks).

On 2025-11-25, `sample_text` and `elicit` fail with `ToolError` when the client didn't declare
the capability. On 2026-07-28 they become multi-round input; see [2026-07-28](#2026-07-28).

```blood
priv layer SlowTools: mcpx.Tools needs { mcpx.Sessions, std.sys.Clock } {
    fn list() -> Vec<mcpx.Tool> { [mcpx.Tool { name: "count", description: .Some("Counts to three") }] }
    fn call(ctx: mcpx.Ctx, _name: str, _args: std.json.Value) -> mcpx.CallToolResult fails { mcpx.ToolError, jsonrpc.RpcError } {
        mcpx.log(ctx, .Info, "counting")
        for i in 1..=3u64 {
            mcpx.progress(ctx, i, 3, "step ${i}")
            std.sys.Clock.sleep(std.time.millis(10))
        }
        mcpx.CallToolResult.text("done")
    }
}
```

## Resources, prompts and completions

```blood
priv layer Docs: mcpx.Resources {
    fn list() -> Vec<mcpx.Resource> {
        [mcpx.Resource { uri: "docs://readme", name: "README", mime_type: .Some("text/markdown") }]
    }
    fn templates() -> Vec<mcp.Resource.Template> { [] }
    fn read(_ctx: mcpx.Ctx, uri: str) -> Vec<mcpx.ResourceContents> fails { jsonrpc.RpcError } {
        if uri != "docs://readme" { fail jsonrpc.RpcError { code: mcp.ERROR_RESOURCE_NOT_FOUND, message: "no ${uri}" } }
        [mcpx.ResourceContents { uri: uri.clone(), mime_type: .Some("text/markdown"), text: .Some("# Hello") }]
    }
}
```

`mcpx.Prompts` has `list` and `get(ctx, name, args)`, which returns `mcpx.GetPromptResult`.
`mcpx.Completions` has `complete(req)`, which returns `mcpx.Completion`. The conformance fixtures
in `conformance_fixtures.blood` implement all four services, the Tasks tools and two
skills. `blood build conformance.server.main` builds them into a server on `$PORT`.

## 2026-07-28

The server tells the revisions apart per request: a 2026-07-28 request carries
`io.modelcontextprotocol/protocolVersion` in its `_meta` (and the `MCP-Protocol-Version`
header over HTTP). Handlers don't need to know which one they're serving.

- **Discovery:** `server/discover` answers the supported versions, the capabilities and
  `instructions`. There's no `initialize` and no session.
- **Headers:** an HTTP request's `Mcp-Method` and `Mcp-Name` headers must match its body, and
  so must any `Mcp-Param-*` header a tool's `x-mcp-header` annotations ask for. A mismatch is
  `400` with `-32020`.
- **Caching hints:** list and read results carry `ttlMs` and `cacheScope`, from
  `mcpx.Server.ttl_ms` (default `0`) and `cache_scope` (default `"private"`).
- **Notifications:** `subscriptions/listen` opens a stream of the list changes and resource
  updates the client opts in to. `mcpx.notify_change(.ToolsList)` (or `.PromptsList`,
  `.ResourcesList`, `.Resource(uri)`) reaches those streams and 2025-11-25 sessions alike.
- **Input from the client:** the server can't send requests, so input is a multi-round
  request (SEP-2322). `mcpx.elicit`, `mcpx.sample_text` and `mcpx.ask` stop the handler when the
  client hasn't answered yet, and the client gets an `InputRequiredResult` listing what to
  answer. The client retries with `inputResponses`, and the handler runs again from the start,
  this time getting its answer. On 2025-11-25 the same calls send a request on the call's
  stream and wait.

```blood
@derive(std.Json, Copy, mcpx.ElicitSchema)
priv struct Confirmation {
    /// Whether to go ahead.
    ok: bool
}

priv layer ConfirmTools: mcpx.Tools needs { mcpx.Sessions, std.sys.Clock } {
    fn list() -> Vec<mcpx.Tool> { [mcpx.Tool { name: "confirm", description: .Some("Asks before acting") }] }
    fn call(ctx: mcpx.Ctx, _name: str, _args: std.json.Value) -> mcpx.CallToolResult fails { mcpx.ToolError, jsonrpc.RpcError } {
        let answer = mcpx.elicit(ctx, "Go ahead?", Confirmation.elicit_schema())?
        match mcpx.accepted<Confirmation>(answer)? {
            .Some(c) => mcpx.CallToolResult.text(if c.ok { "going ahead" } else { "stopped" }),
            .None => mcpx.CallToolResult.text("action: ${answer.action}"),
        }
    }
}
```

`@derive(mcpx.ElicitSchema)` writes `Confirmation.elicit_schema()` from the struct, and
`mcpx.accepted<Confirmation>` decodes an accepted answer into it (`None` when the user declined
or cancelled). A field's literal default (`= true`, `= 3`, `= "Ada"`) becomes the schema's
`default`; an enum default isn't a literal to the deriver and is left out. An elicitation
asks only for a flat object, so the deriver refuses fields
other than strings, booleans, numbers, field-less enums (one choice), `Vec`s of them (several
choices), and `Option`s of these (optional).

Because the handler runs again on each round, anything it did before asking happens again.
`mcpx.ask_all(ctx, requests, state)` asks for several inputs at once and sets the
`requestState` the client carries to the next round, readable there as `ctx.request_state`.
The server signs it with a per-process key, together with the caller's principal, the method,
the tool or prompt name or resource URI, and the time it was issued. A retry with a state that
was forged, issued for another caller or request, or issued more than
`Server.request_state_ttl_ms` ago (default 10 minutes) fails `-32602`. A request for input
the client didn't declare a capability for fails `-32021`.

## Tasks

With `mcpx.Server.tasks: true`, a tool whose `execution.taskSupport` is `optional` or
`required` runs as a task for a 2026-07-28 client that declares the
`io.modelcontextprotocol/tasks` extension. The client gets a `CreateTaskResult` at once and
polls with `tasks/get`. The handler keeps running and doesn't change:

```blood
priv layer ReportTools: mcpx.Tools needs { std.sys.Clock } {
    fn list() -> Vec<mcpx.Tool> {
        [mcpx.Tool {
            name: "report",
            description: .Some("Builds a long report"),
            execution: .Some(mcpx.ToolExecution { task_support: "optional" }),
        }]
    }
    fn call(_ctx: mcpx.Ctx, _name: str, _args: std.json.Value) -> mcpx.CallToolResult fails { mcpx.ToolError, jsonrpc.RpcError } {
        std.sys.Clock.sleep(std.time.millis(10))
        mcpx.CallToolResult.text("report ready")
    }
}
```

- Input a task's handler asks for (`mcpx.elicit`, `mcpx.ask`) shows on `tasks/get` as
  `input_required`, and the handler waits for the client's `tasks/update`.
- `tasks/cancel` cancels the task; the handler sees `mcpx.cancelled(ctx)`.
- A finished task stays readable for `task_ttl_ms` (default 10 minutes), and `tasks/get`
  suggests polling every `task_poll_ms` (default 500).
- A `required` tool fails `-32021` for a client without the extension.
- The server holds at most `max_tasks` tasks (default 10,000) and `max_tasks_per_client` per
  identified client (default 100, see [Who the client is](#who-the-client-is)), counting
  finished ones until they expire. Past either, the call fails `-32603` with the limit in
  `data` (`{"limit":"tasksPerClient","max":100}`). Clients nothing identifies share one key,
  which only `max_tasks` bounds.
- A task created by an authenticated caller is bound to that principal: `tasks/get`,
  `tasks/update` and `tasks/cancel` from anyone else fail `-32602` as for an unknown task.
  Without authentication, anyone who has a task's id (128 random bits) can reach it.
- A tool named in `deferred_task_tools` doesn't start as a task. It can gather input through
  multi-round requests first, then call `mcpx.start_task(ctx)` to answer with the task and
  continue in it.
- `subscriptions/listen` with `taskIds` streams `notifications/tasks` for those tasks.

## Skills

The Skills extension (SEP-2640) publishes [Agent Skills](https://agentskills.io) as resources:
each file of a skill is a `skill://` resource. Build a skill with `mcpx.skill` and put it in
`mcpx.Server.skills`:

```blood
let skill = mcpx.skill("skill://git-workflow", [
    mcpx.SkillFile.text("SKILL.md", "---\nname: git-workflow\ndescription: Follow this team's Git conventions\n---\n\nBranch from main.\n"),
])?
let server = mcpx.Server { info: mcp.Implementation { name: "docs", version: "1.0.0" }, skills: [skill] }
```

`mcpx.skill` parses the `SKILL.md` frontmatter as YAML and checks the skill: its name, its
description, that the URI's last segment is the name, and the per-skill limits (512 files,
16 MiB). Frontmatter is at most 64 KiB, and at most 256 KiB once its YAML aliases are expanded. It fails `mcpx.SkillError` otherwise. `mcpx.load_skills("skills", "skill://")` loads
every directory under `skills` that holds a `SKILL.md`, nested ones included.

The server then declares the extension with `directoryRead: true`, lists every skill file in
`resources/list`, serves them from `resources/read` (text, or base64 for binary files), and
answers `skills/list`, `skills/get` and `resources/directory/read`. Entries carry each file's
SHA-256 digest and size. This works on both revisions.

A server is copied for the requests it answers, its skills' bytes included. A program with many
or large skills, or one that chooses a server per request (`mcpx.Servers`), can keep the bytes
itself: `skill.without_contents()` is the skill with each file's path, size and digest but not
its bytes (`SkillFile.stored`). A server holding those lists and describes the skills as
before, and asks its `mcpx.Resources` layer to `read` a file's URI; that layer can find the
skills it kept by `ctx.endpoint` and answer with `mcpx.read_skill_file(kept, uri)`. With 16
skills of 1 MiB chosen per request, a test server answering 16 clients at once peaked at
311 MiB with the bytes in the server, and at 27 MiB without them.

## MCP Apps

MCP Apps (`io.modelcontextprotocol/ui`, SEP-1865) lets a host render a tool's results in an
HTML view the server serves as a `ui://` resource. Set `mcpx.Server.apps: true` to declare the
extension, name the view in the tool's `_meta.ui`, and serve the view from `mcpx.Resources`:

```blood
let tool = mcpx.app_tool(mcpx.Tool { name: "weather", description: .Some("Shows the forecast") }, .View { resource_uri: "ui://weather/view.html" })?
let listed = mcpx.app_resource("ui://weather/view.html", "Weather view", mcpx.AppResourceMeta { prefers_border: .Some(true) })?
let read = mcpx.app_contents("ui://weather/view.html", "<!doctype html><title>Weather</title>", mcpx.AppResourceMeta { prefers_border: .Some(true) })
```

- `.View { resource_uri, visibility, entrypoint }` names the view. `visibility` defaults to
  the model and views both; `entrypoint: true` lets the user open the view from the host's
  list of apps. `.AppOnly` marks a tool only views call.
- `mcpx.AppResourceMeta` holds the view's `csp`, `permissions`, `domain`, `prefers_border`
  and display modes. Put it on both the listed resource and the read contents; hosts read
  the contents first.
- A host that doesn't render views still calls the tool, so its result needs text.
  `mcpx.client_renders_apps(ctx)` says whether this client renders them.
- On the client, `mcpx.tool_view(tool)` answers the view a listed tool names, and
  `mcpx.apps_client_extension()` is the capability to declare under `extensions`.

Tools, resources, contents and tool results all carry `_meta` as JSON text in their `meta`
field.

## Events

[Events](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md)
(`io.modelcontextprotocol/events`, SEP-3415) let a client subscribe to things that happen
upstream, such as a new incident or a push to a repository, and get an event for each. The
extension is defined for 2026-07-28. A server lists its event types and reads their events in
an `mcpx.Events` layer. The check function, `check`, gets a subscription's arguments and cursor
and answers the events since the cursor and the position after them. With no cursor it answers
the current position and no events ("start from now"). The cursor is opaque to clients, so it
can be the upstream's own position:

```blood
@derive(Copy, std.Json, std.JsonSchema)
priv struct Tick {
    second: u64
}

priv layer Ticks: mcpx.Events needs { std.sys.Clock } {
    fn list() -> Vec<mcpx.EventType> {
        [mcpx.EventType { name: "clock.tick", description: "Fires every second", payload_schema: Tick.json_schema().encode(), poll_ms: 1_000, check_ms: 1_000 }]
    }
    fn validate(name: str, _arguments: std.json.Value) fails { mcpx.EventError } {
        if name != "clock.tick" { fail mcpx.EventError.NotFound }
    }
    fn check(req: mcpx.EventRequest) -> mcpx.EventBatch fails { mcpx.EventError } {
        let now = std.sys.Clock.wall().ns.to_u64() / 1_000_000_000
        let .Some(c) = req.cursor else { return mcpx.EventBatch { cursor: .Some("${now}") } }
        let from = std.num.parse_u64(c) ?? fail mcpx.EventError.InvalidParams { message: "not a clock.tick cursor" }
        let events: Vec<mcpx.EventEmit> = []
        for s in from + 1..now + 1 {
            events.push(mcpx.EventEmit { data: std.json.encode(Tick { second: s }), event_id: "${s}" })
        }
        mcpx.EventBatch { events, cursor: .Some("${now}") }
    }
}
```

The server declares the extension in `server/discover` and serves `events/list`, poll
(`events/poll`) and push (`events/stream`) for each event type:

- **Poll** calls `check` directly; the result suggests `nextPollMs` from `poll_ms`.
- **Push** checks every `check_ms`, sooner while the batch says `has_more`. The stream starts
  with `notifications/events/active`, sends a heartbeat with the current cursor every
  `Server.event_heartbeat_ms` (30 s; the client may ask for 1 s to 5 min), and ends when the
  client closes it. A push stream holds a worker only while a check runs.
- **Failures:** `mcpx.EventError` is `InvalidParams` (`-32602`), `NotFound` (`-32023`),
  `Forbidden` (`-32024`), `ResourceExhausted` (`-32025`), `Unsupported` (`-32026`), and two that
  may pass: `Upstream` (`-32603`) and `Failed { code, ... }`. On a poll each is a JSON-RPC
  error. A push stream reports the two that may pass (`notifications/events/error`) and goes
  on; the others end it (`notifications/events/terminated`). `mcpx.event_args<T>(arguments)`
  decodes the arguments, failing `InvalidParams`.
- **Each event** gets the event type's name, a random `eventId` unless the upstream gave one,
  `now` as its `timestamp` unless it has one, and as its `cursor` its own, else the batch's
  for the last event and the one read from for the others.
- **Routing headers:** over HTTP, the events methods that name an event type need `Mcp-Name`
  (`400` `-32020` otherwise).

For an upstream with no history to read, such as webhooks or a message bus, emit events into
`mcpx.EventBuffer.Memory(max_age_ms, max_events)` with `mcpx.EventBuffer.emit(name, event)`, and
answer `check` with `mcpx.EventBuffer.read(req)`, filtering the events by the arguments. Its
cursors don't survive a restart: a client resuming with an older one is told `truncated`.

### Webhook delivery

Provide `mcpx.Webhooks.Memory(config)` instead of `mcpx.Webhooks.None` and the server serves
`events/subscribe` and `events/unsubscribe` too, for the event types whose `delivery` lists
`.Webhook` (the default). A client subscribes with an `https` callback URL and a Standard
Webhooks secret (`whsec_` and the base64 of 24 to 64 bytes), and the server POSTs each event
to it, signed (`webhook-id`, `webhook-timestamp`, `webhook-signature`), with
`X-MCP-Subscription-Id`. `mcpx.serve_http` runs the deliveries on `config.workers` workers of
its own. The deliveries need a `tls.Tls` layer, such as `tls.Unaudited`: provide it once, at
`main` or the test's root, in or around the `provide` that holds `mcpx.Webhooks.Memory`, and a
`crypto.Crypto` layer, such as `crypto.Unaudited`, to sign them (`mcp.events.sign_webhook`).

```blood
let config = mcpx.WebhookConfig { max_ttl_ms: 900_000, default_ttl_ms: 900_000 }
```

- **Authenticated callers only.** A subscription belongs to the caller's principal, so
  `events/subscribe` without one is `Forbidden` (`-32024`): serve with `serve_http_auth`.
  `anonymous: true` accepts callers without one, which SEP-3415 forbids. They all share one
  owner, so anyone who knows a subscription's URL, event name and arguments can unsubscribe
  it, and every new anonymous subscription is verified.
- **Identity.** The id is derived from the owner, URL, event name and arguments (compared as
  canonical JSON), so subscribing again refreshes it: a new lifetime, a new secret (the old one
  still signs for `secret_grace_ms`), and a `deliveryStatus` in the result.
- **Lifetime.** The client's `ttlMs` is clamped to `min_ttl_ms` and `max_ttl_ms`; without one
  it gets `default_ttl_ms`. Subscriptions are kept in memory, so no-expiry (`ttlMs: null`) gets
  `max_ttl_ms`. After a restart a client's next refresh resubscribes it from its cursor.
- **Verification.** Before the first delivery to a URL for a principal, the server POSTs a
  `verification` envelope and expects its `challenge` echoed back, otherwise
  `CallbackEndpointError` (`-32027`). `pre_verified` lists URL prefixes that skip it. At most
  `verifications_per_host` (10) a minute go to one host.
- **Targets.** Callback URLs must be `https`, and the address a host resolves to must be
  global: it's checked when connecting, at every delivery, and redirects aren't followed.
  `allow_http` and `allow_private` lift these for tests.
- **Delivery.** Each subscription's messages go out in order, one at a time. A failed one is
  retried after each of `retry_delays_ms`, then given up on; `410` and `413` aren't retried,
  and an event over 256 KiB goes as a `gap`. A body's `cursor` is safe to persist. A
  subscription whose endpoint failed `suspend_failure_pct` (95) percent of at least
  `suspend_min_attempts` (100) POSTs in `suspend_window_ms` (an hour) is suspended; one POST
  probes it every `probe_after_ms`, and a refresh resumes it. A subscription the check function
  ends gets a `terminated` envelope.
- **Fairness.** The workers take turns between clients, so one client's backlog doesn't starve
  the others, and at most `max_in_flight_per_host` (1) POSTs go to one host (host and port) at
  once, so a slow endpoint holds up one worker while other hosts' deliveries go out.
- **Limits.** `max_subscriptions` (10,000) in all, `max_per_url` (100) per client and URL, and
  `max_per_client` (1,000) per identified client, past which `events/subscribe` is
  `ResourceExhausted` (`-32025`). The client is the caller's principal, else its IP address
  behind `HttpConfig.trusted_proxies`, else its session (see
  [Who the client is](#who-the-client-is)). Anonymous callers nothing identifies share one
  client, which `max_per_client` doesn't limit.
- `mcpx.Webhooks.list()` describes the live subscriptions without their callback URLs or
  secrets, for a health page. Their arguments are there to group by; whether to show them is
  the program's call.
- **Logging.** `mcpx.Webhooks.Memory` logs to `std.Log` (target `mcpx.webhooks`): each
  `events/subscribe` and `events/unsubscribe` with its outcome and the names of its arguments
  (`argument_names`; values can hold secrets), each POST with its `webhook-id`, kind, attempt,
  outcome and duration, and each retry given up, suspension, expiry and termination. Lines
  written while answering a request carry its `X-Request-ID` as `request_id` when it has one.
  Callback URLs are logged as their scheme and host only (`mcpx.callback_shown`), and secrets
  never.
  Provide a `std.Log` layer for it (`std.Log.Null` drops them).

### Known clients

By default every client gets SEP-3415. No client known (December 2026) follows it in full, so
`Server.events_compatibility = .KnownClients` adds the workarounds they need:

- ChatGPT implements an earlier draft. A client that calls itself `openai-mcp` (its
  `clientInfo.name` or `User-Agent`) and doesn't declare the extension gets its dialect: Events
  on 2025 sessions too (`events/list`, `events/subscribe`, `events/unsubscribe`), `-32015` for
  `CallbackEndpointError`, `events/list` offering webhook delivery alone (and leaving out event
  types without it), and no `gap` or `terminated` envelopes.
- `capabilities.events` next to the extension on 2026-07-28 (and on ChatGPT's 2025 sessions):
  ChatGPT and `@ai-sdk/mcp` 2.0 read only it.
- The event's `eventId` as its `webhook-id`, rather than a fresh id per message, for a client
  that doesn't declare the extension and for `@tanstack/ai-mcp` 1.3, which does.
- The events methods without `Mcp-Name`, which clients on the MCP TypeScript SDK 2.4
  (`@mastra/mcp` 2.10, `@ai-sdk/mcp` 2.0) don't send. One that doesn't match is still refused.

`events_interop_tests.blood` checks the AI SDK, TanStack AI and Mastra end to end with
`KnownClients`, and the Python SDK's Events client (python-sdk PR 3822) with the default.
`ts_sdk_tests.blood` checks the TypeScript SDK's Events client by poll, push and webhook.

### On the client

```blood
let ticks: Vec<str> = []
c.follow_events("clock.tick", std.json.Value.Null, mcpx.FollowOptions {}, { sig =>
    if sig is .Event { occurrence } { ticks.push(occurrence.event_id.clone()) }
    ticks.len() < 2
})?
```

`follow_events` receives a subscription's events whichever way the event type offers them,
push first, until the callback answers `false`. It reconnects a dropped push stream from its
last cursor after a random jitter, treats a stream with no message for three heartbeats as
dropped, drops repeated event ids, and fails with the server's error when the subscription is
terminated. `FollowOptions.delivery` forces a mode and `cursor` resumes. Polls wait the
server's `nextPollMs`, at least `poll_floor_ms` (default 1 000) and at most `poll_ceiling_ms`
(default 60 000). The protocol's own
requests are `list_events`, `poll_events`, `stream_events`, `subscribe_webhook` and
`unsubscribe_webhook`. A webhook receiver checks each delivery with
`mcp.events.verify_webhook(secret, mcp.events.WebhookHeaders { id, timestamp, signature }, body, now_s)`
(it `needs { crypto.Crypto }`, such as `crypto.Unaudited`), and `mcpx.new_webhook_secret()`
makes a secret.

## Authorization

### On the server

`mcpx.serve_http_auth(server, config, auth, listener)` serves like `serve_http`, but every
request needs a bearer token. Provide an `mcpx.TokenVerifier`:

- `mcpx.TokenVerifier.Jwt(config)` checks JWT access tokens (RFC 9068) with
  [blood-jwt](https://github.com/jamesward/blood-jwt): the signature against the issuer's keys,
  `iss` (`config.issuer`, exactly), `exp`, `nbf` and `iat` (with `leeway_s`, 30 s), and `typ`
  when `config.typ` is set. It takes the keys from a `jose.KeySet`, usually
  `jose.KeySet.Remote(jose.JwksSource { url: jwks_uri })`, which caches them and picks up
  rotated ones. RS256, PS256, ES256, ES384 and EdDSA are accepted by default; HS* never is,
  since an issuer's published keys are public. `scope` (or an `scp` array) and `client_id` (or
  `azp`) feed the principal.
- `mcpx.TokenVerifier.Introspection(config)` asks the authorization server about each token
  (RFC 7662), authenticating with `config.client_id` and `client_secret`. A token is accepted
  only when the answer's `active` is `true` and its `exp` hasn't passed. Answers are kept by
  the SHA-256 of their token (never the token): an active one for `config.cache_ms` (60 s) at
  most and never past its `exp`, a refusal for 5 s, up to `config.cache_entries` (10,000)
  answers, dropping the one stored first. At most `config.max_concurrent` (4) calls run at
  once; past it, a token nothing is kept for gets `503` at once instead of holding a worker.
- `mcpx.TokenVerifier.Static(tokens)` accepts a fixed list of tokens, each with its
  `mcpx.Principal`.

A request to the endpoint without `Authorization: Bearer <token>`, or from a host
`allowed_hosts` doesn't list, is answered before its body is read. The token itself is
checked once the body has come, on a worker, since a verifier may block.

`Jwt` with `jose.KeySet.Remote`, and `Introspection`, reach the authorization server over
HTTPS, so they need a `tls.Tls` layer, such as `tls.Unaudited`, provided once at `main` around
the `provide` that holds them.

```blood
let auth = mcpx.AuthConfig {
    resource: "http://localhost:3000/mcp",
    authorization_servers: ["https://auth.example.com"],
    required_scopes: ["mcp:read"],
}
mcpx.serve_http_auth(server, mcpx.HttpConfig {}, auth, listener)
```

- The token's `audience` must name `auth.resource` (RFC 8707), and it must hold every scope
  in `required_scopes`.
- A refused request gets `401` (`403` for a missing scope) with a `WWW-Authenticate`
  challenge naming the metadata URL and the scopes (RFC 6750, RFC 9728).
- The Protected Resource Metadata is served at
  `/.well-known/oauth-protected-resource` plus the resource's path, and at the root.
- A 2025-11-25 session belongs to the principal that created it; another principal's token
  gets `403` on it.
- `mcpx.principal(ctx)` answers who called, on both revisions.

### On the client

Set `ClientConfig.oauth` and the client authorizes when a server answers `401`:

- It reads the server's Protected Resource Metadata (from the challenge's
  `resource_metadata`, else its well-known URLs) and checks its `resource` names the server:
  the server's URL itself, or its origin or a parent path only when the metadata was served at
  that resource's own well-known URL (as Cloudflare's workers-oauth-provider does). It then
  reads the authorization server's metadata, whose `issuer` must match exactly. A server
  without metadata is treated as a 2025-03-26 one.
- `authorization_servers` lists the issuers the client trusts. When it isn't empty, the
  authorization server the MCP server names must be one of them, at the first discovery and
  when the server moves. A `client_secret` (pre-registered, or for `client_credentials`) is
  sent only to a listed issuer, so it must name the issuer; otherwise the client fails
  `ClientError.Auth` before sending anything. `"*"` trusts any issuer, for tests only.
- Every OAuth URL (the metadata, the issuer, and the authorization, token and registration
  endpoints) must be `https`, or `http` on `localhost`, `127.0.0.1` or `[::1]`. OAuth requests
  don't reach private, loopback or link-local addresses unless the MCP server's own URL is
  local (`localhost` or a non-global IP address, for development) or the issuer is listed by
  name in `authorization_servers`. They read at most 1 MiB of each response.
- It identifies itself with `client_id` and `client_secret` when given, else its
  `client_metadata_url` (a Client ID Metadata Document) where the authorization server
  supports them, else by Dynamic Client Registration.
- It asks for the challenge's `scope`, else the metadata's `scopes_supported`, plus
  `offline_access` when offered; runs the authorization code flow with PKCE (S256), `state`,
  `resource` and the RFC 9207 `iss` check; and authenticates at the token endpoint with
  `client_secret_basic`, `client_secret_post` or nothing, as registered.
- A refused token is refreshed; a second refusal checks whether the server moved to another
  authorization server. A `403` with `insufficient_scope` asks for the extra scopes, at most
  twice per request.
- `client_credentials: true` uses that grant instead, for a client acting on its own behalf.

## Skills, views and other files

Keep skills, app views and other assets as ordinary files beside the server, and read them
at startup. `mcpx.read_assets` reads every file under each directory into a
`Vec<mcpx.AssetFile>` (a path starting with the directory, and the bytes).
`mcpx.skills_of` builds the skills under one directory, and `mcpx.asset_text` reads a file
by path:

```blood
let files = mcpx.read_assets(["skills", "apps"])?
let skills = mcpx.skills_of(files, "skills", "skill://")?
let view = mcpx.app_contents("ui://weather/view.html", mcpx.asset_text(files, "apps/weather/view.html") ?? "", mcpx.AppResourceMeta {})
```

`mcpx.load_skills("skills", "skill://")` does the first two steps for skills alone.

### Embedding them in the program

A program shipped as a single binary, such as a stdio CLI, can embed the files instead.
Blood can't read files while compiling yet, so `mcpx.embed.main` writes them into a `.blood`
file to check in:

```sh
blood run mcpx.embed.main -- --namespace myapp.assets -o assets.blood skills apps
```

`myapp.assets.files()` then returns the same `Vec<mcpx.AssetFile>` that `mcpx.read_assets`
would, so only the first line changes:

```blood
let files = myapp.assets.files()
```

Text files are embedded as strings and other files as bytes. Each byte of a binary file is
a literal in the source, so large files slow compiling; `mcpx.embed.main` warns about files
over 1 MiB. So an edited file can't ship without regenerating, add a test that
`mcpx.embed.check` passes:

```blood
assert mcpx.embed.check(["skills", "apps"], "myapp.assets", "assets.blood")?
```

This package embeds its own conformance fixtures this way, from `fixtures/`.

## A client

`mcpx.Client.connect` negotiates 2026-07-28 with `server/discover`, and falls back to
`initialize` and a session when the server doesn't speak it. Set `preferred: .V2025_11_25` to
skip discovery.

```blood
let c = mcpx.Client.connect(mcpx.ClientConfig { url: url.clone(), preferred })?
defer c.close()
let names = c.list_tools()?.map { t => t.name.clone() }
let result = c.call_tool("greet", std.json.Value.parse("{\"name\":\"Blood\"}") ?? std.json.Value.Null)?
```

The client `needs { mcpx.ClientIo }`: `std.sys.Host`, `std.tasks.Tasks`, an `mcpx.InputHandler`,
`http.DnsLookup`, and `http.TlsNone` (or, for `https://`, `http.tls.Live` with a `tls.Tls` layer
such as `tls.Unaudited`, provided once at `main`).

- **Lists** (`list_tools`, `list_resources`, `list_prompts`, `list_resource_templates`) follow
  `nextCursor` across pages. A tool whose `inputSchema` isn't an object, or whose
  `x-mcp-header` annotations are invalid, is left out with a warning on standard error.
- **Calls:** `call_tool`, `read_resource`, `get_prompt`, `complete`, `ping`, and `request` for
  any other method. On 2026-07-28 the client sends `Mcp-Method`, `Mcp-Name` and the
  `Mcp-Param-*` headers a tool's annotations ask for (`mcp.client.extract_mcp_headers`:
  integers are sent in canonical form, and a call whose annotated argument doesn't have its
  declared type fails with `ClientError.Protocol` before it's sent).
- **Input:** `mcpx.InputHandler.answer(method, params)` answers elicitation, sampling and roots
  requests. Declare `elicitation`, `sampling` and `roots` in `ClientConfig.capabilities` only
  when the handler answers them. On 2026-07-28 the client answers each `InputRequiredResult`
  and retries, up to `max_rounds` (default 8). On 2025-11-25 it answers requests on the call's
  stream and on the session's standalone stream.
- **Skills:** `list_skills`, `get_skill`, `load_skill(entry)`, `read_skill_file(entry, uri)`
  and `read_directory(uri)`. Loading reads only the `SKILL.md`, and reading checks each file's
  size and digest against the entry, and a `SKILL.md`'s frontmatter too. A mismatch, or a file
  the entry doesn't list, fails `ClientError.Verification`, and the content must not be used.
- **Timeouts:** `ClientConfig.timeout_ms` (default 60 000) bounds each whole exchange, a
  request, discovery, resuming a 2025-11-25 stream or an OAuth exchange, however the server
  keeps it going; past it the call fails `Transport`. The session's standalone stream and
  `events/stream` are long-lived and have no such bound. A 2025-11-25 stream's `retry` is
  honored up to 30 s.
- **Failures:** `mcpx.ClientError` is `Transport`, `Rpc { code, message, data }`, `Protocol`,
  `Verification`, `Auth`, or `Unauthorized` (a refusal authorizing didn't fix). A peer's body
  quoted in an error is cut to 512 bytes.

## stdio

`mcpx.serve_stdio(server, workers)` reads one message per line (4 MiB at most) from standard
input until it ends, on either revision. Requests run on up to `workers` tasks, so a handler
waiting on the client (for sampling, say) doesn't stop the server from reading the reply.
Nothing else may write to standard output; log to standard error.

There's one session, opened with `mcpx.STDIO_LIMITS`: it never expires and isn't ended to make
room for others, and its other limits are `SessionLimits`' defaults.

## Limitations

### SSE streams

- **Every running handler holds a worker.** A `tools/call`, `prompts/get` or
  `resources/read` holds a worker until its handler returns, and so does an Events `check`
  while it runs. With the default `workers: 16`, 16 slow tool calls leave other requests
  waiting. Raise `HttpConfig.workers` for servers with long calls. Open streams with no
  handler running (standalone `GET`, `subscriptions/listen`, `events/stream`, resumed
  streams) hold no worker.
- **Stream messages stay in memory for a while.**
  - A request's stream keeps its messages, up to `SessionLimits.max_backlog_bytes` across all
    streams, until it's delivered. If the connection dropped (or the handler called
    `mcpx.close_connection`), they wait `resume_ms` for a client to resume with
    `Last-Event-ID`. A message sent while no client is connected, on a stream that has no room
    left to keep it, is lost.
  - A session that never sends `DELETE` lasts until it's idle for `idle_ms`, or until
    `max_sessions` others of its client push it out. Expired sessions and streams are found once a second.
- **A standalone stream can't be resumed.** It keeps no messages and is dropped when its
  connection closes. A `Last-Event-ID` naming it gets `404`, and what was sent while no client
  listened is lost.
- **No stream means no notification.** A message that isn't part of a request, such as
  `mcpx.resource_updated`, goes only to 2025-11-25 standalone streams and 2026-07-28 listen
  streams. When none is open, the message is dropped.
- **Waiting is polling.** A resumed stream checks for new messages every 10 ms. A handler
  waiting on the client (`mcpx.request`, `mcpx.sample_text`, `mcpx.elicit`) checks for the reply
  every 5 ms.
- **Writes to one socket aren't serialized.** On a standalone stream, the 15-second keep-alive
  comment and a notification from another task could interleave on the wire. Request streams
  are written by one task and aren't affected.
- **The HTTP subset is small.** HTTP/1.1 only, with no TLS. Request bodies need a
  `Content-Length`; a chunked request gets `411`.

### Cancellation

- **A handler stops only if it checks.** A cancelled request gets no response, but its
  handler runs to the end unless it calls `mcpx.cancelled(ctx)`. `mcpx.request`,
  `mcpx.sample_text` and `mcpx.elicit` check while they wait on a 2025-11-25 client.
- **How a client cancels depends on the transport.** On 2025-11-25 and on stdio it sends
  `notifications/cancelled`. On 2026-07-28 Streamable HTTP it closes the connection, as the
  spec says, and a `notifications/cancelled` there is ignored: with no session, it can't say
  whose request it means. A reset connection is noticed at once. A connection closed
  cleanly is noticed at the first write that fails, within about one `keep_alive_ms`: pkg/http keeps the request open past the client's FIN so that its answer
  can still go out. Then the request is cancelled, and its stream counts no more against
  `max_streams_per_client`. A client that only half-closes its connection gets its answer.
- **A dropped 2025-11-25 connection doesn't cancel.** This follows that revision's spec:
  disconnection isn't cancellation. The handler finishes, and its messages wait for a resume.
- **A request to a client that went away waits.** `mcpx.request` waits for its full timeout
  (60 s by default) when the client vanished without cancelling.
- **Stopping the server isn't immediate.** Cancelling the task scope of `serve_http` stops
  accepting connections and ends idle and streaming connections within about a second. A
  handler that's running continues until it next sleeps, waits on a socket or returns.

## Not yet

- In authorization: a browser for interactive consent (the client takes the code from the
  authorization server's redirect), and the kit's extension scenarios for JWT client
  authentication, DPoP, enterprise-managed authorization and workload identity.
- In Events: push over stdio, a durable webhook store, `notifications/events/list_changed`,
  the receiver well-known document, and the client's own webhook receiver.
- Pagination on the server: lists, `skills/list` and directory reads return one page.
- Skills whose content is generated (`"resources": "dynamic"`) on the server. The client
  accepts them, with nothing to verify.
- Derived resources and prompts: their layers are written by hand.
- On the client: stdio, `subscriptions/listen`, and calling tools as tasks.

## Testing

```sh
blood test     # unit tests, plus Docker-backed tests when a daemon answers
blood check && blood lint
```

| File | Covers |
|---|---|
| `dispatch_tests.blood` | Parsing, every method, errors, logging levels, progress, a server-to-client request round trip |
| `modern_tests.blood` | 2026-07-28: era detection, `_meta`, discovery, caching hints, multi-round input, signed state, headers, `subscriptions/listen`, tasks |
| `derive_tools_tests.blood` | `@derive(mcpx.ToolService)`: schemas, argument decoding, results, failures, `mcpx.Ctx` |
| `skills_tests.blood` | Frontmatter parsing, skill checks, digests, directory reads, `read_assets`, `load_skills`, embedding (`assets.blood` is current), skills without their contents (read through `mcpx.Resources` by `ctx.endpoint`, and what a request copies) |
| `clients_tests.blood` | Client keys: principal, `X-Forwarded-For` behind `trusted_proxies`, session; `ctx.client` and `EventRequest.client` over HTTP; `max_streams_per_client` |
| `auth_tests.blood` | Server authorization: the metadata document, challenges, scopes, audiences, sessions bound to their principal |
| `events_tests.blood`, `event_buffer_tests.blood` | Events: listing, poll, push streams, heartbeats, errors, the event buffer |
| `webhook_tests.blood` | Webhook delivery: secrets, URLs, signatures (Standard Webhooks' vector), TTLs, verification, retries, refresh, unsubscribe, termination, limits per client and URL |
| `events_compat_tests.blood` | `KnownClients`: ChatGPT's dialect on 2025 sessions, `capabilities.events`, `eventId` webhook-ids, optional `Mcp-Name` |
| `client_events_tests.blood` | The Events client against this server |
| `events_interop_tests.blood` | AI SDK, TanStack AI, Mastra and the Python SDK's Events client, over webhooks (Docker) |
| `http_transport_tests.blood` | Status codes and headers over a real socket, cancelling by resetting or closing the connection, keep-alive comments and the switch of a slow JSON answer to SSE, idle keep-alive connections that hold no worker, `max_connections`, `max_sessions` and `resume_ms` over HTTP, mounting in a site's routes (shared `GET /`, `Accept` ranking, the site's `check_head`, a clashing `POST`) |
| `adversarial_server_tests.blood` | The server under hostile clients: `max_queued_jobs`, a 2026-07-28 job dropped when its client left, `max_streams`, the bearer check before the body, `max_sessions` per client, `max_sessions_each`, the introspection cache |
| `sessions_tests.blood` | Session limits on a test clock: `max_sessions`, idle expiry, `max_session_bytes`, responses kept only while awaited, what `close` forgets, `resume_ms`, `max_backlog_bytes`, standalone streams keeping nothing |
| `stdio_transport_tests.blood` | stdio, including a sampling round trip |
| `client_tests.blood` | The client against this server on both revisions: tools, input, resources, prompts, completions, skills |
| `readme_tests.blood` | The examples in this README |
| `conformance_tests.blood` | The conformance kit in Docker: 2025-11-25, `server-sse-polling`, 2026-07-28, Tasks, Skills |
| `client_conformance_tests.blood` | The kit's client scenarios, run with `npx` on the host |
| `ts_sdk_tests.blood` | The TypeScript SDK v2 in Docker, both ways and on both revisions, Skills, MCP Apps and Events included |
| `apps_tests.blood` | MCP Apps metadata on tools, resources and contents |
| `python_sdk_tests.blood` | The Python SDK in Docker: its client against the fixtures and a derived service (the SDK checks structured content against the output schema), and this client against its server, elicitation and sampling included |

The Docker-backed tests use
[blood-testcontainers](https://github.com/jamesward/blood-testcontainers). They run the kit and
the Python client on the host network, so these clients reach the server at a real `localhost`
URL. The first run builds the images `blood-mcp-conformance:0.1.16`,
`blood-mcp-conformance:0.2.0-alpha.12`, `blood-mcp-python-sdk:1.30.0` and
`blood-mcp-ts-sdk:2.6.0-apps2.2.0`. Without a Docker
daemon, these tests return early and pass.

The client scenarios need the client binary. Build it and name it in `MCP_CONFORMANCE_CLIENT`;
without that variable (or without `npx`), the test returns early and passes:

```sh
blood build conformance.client.main -o /tmp/mcp-conformance-client
MCP_CONFORMANCE_CLIENT=/tmp/mcp-conformance-client blood test client_conformance_tests.blood
```
