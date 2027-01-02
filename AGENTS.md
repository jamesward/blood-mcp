This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

The repository is a workspace: the `mcpx` package at the root, and `conformance/`, the conformance server and client programs. They're a package of their own because only a project's own root may wire `std.tasks.PoolTasks`, and `mcpx` is fetched by other projects. Grants live in `workspace.blood`.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` and `blood-skill` MCP servers (in `.mcp.json` and `.kiro/settings/mcp.json`). Read the relevant ones before working.

## Dependencies

blood-testcontainers comes from GitHub (`.Git`, branch `main`, pinned by `package.lock`). After
a change there is pushed, run `blood pkg update testcontainers` here.

`pkg/mcp` (with `mcp.client`, `mcp.events`, `mcp.http`, `mcp.oauth`, `mcp.skills` and `mcp.tasks`) and `pkg/jsonrpc` come with Blood. This package only adds to them: use their types, errors, versions, codecs, validators and line framer, and when a Blood release covers something here, delete it. `mcp.Session` isn't the server core: it holds one connection, can't send requests to the client (`feed` has no response arm; sampling and roots are out of its scope), has no `Tool.execution` or `Resource._meta`, and maps `2025-03-26` to `2025-11-25`. Check again on each release.

## Exceptions

What stays after comparing this package with Blood 0.0.30's `std.sig`, `pkg.sig` and the `pkg/mcp` packages:

- `mcpx.Tool`, `Resource`, `ResourceContents`, `Content`, `CallToolResult`, `PromptMessage`, `GetPromptResult` and `Role`: `mcp.Tool` has no `execution`, `mcp.Resource` has no `_meta`, and pkg/mcp's tool, content, result and prompt types neither derive `std.Json` nor have public encoders or decoders, so only `mcp.Session` can write them; `mcp.client`'s decoders are private and its `Content` has no `annotations` or `_meta`.
- `mcpx.serve_http`: `mcp.http.Server` answers a client's POSTed response with 400 (no sampling or elicitation over HTTP), and has no `Last-Event-ID` resumption, bearer auth, shared program routes, per-client limits, Events, tasks or keep-alive timer; `Server.with_session` (still in 0.0.30) only hands its `mcp.Session` to extension helpers.
- `mcpx.serve_stdio`: `mcp.stdio.Runner` drives one `mcp.Session` one event at a time, so a handler waiting on the client would block reading its reply.
- `mcpx.Client`: `mcp.http.Client` answers a 2025-11-25 server's elicitation, sampling and roots requests with -32601 and only after the call ends, doesn't resume a dropped SSE stream (`SseDecoder` drops `id` and `retry`), drives no `input_required` rounds, and has no OAuth retry, Events stream or Skills verification.
- The client's `server/discover` fallback (`Client.connect`): `mcp.client.classify_http_probe` takes the HTTP status and body, which mcpx's request layer turns into `ClientError`s; it also refuses a server that answers discovery without 2026-07-28, which mcpx then initializes.
- Host and Origin checks (`host_allowed`, `mcpx.host_of_authority`): `mcp.http`'s are private to `mcp.http.Server.handle`, and its `allowed_hosts` match `host:port`, not mcpx's port-free hosts or `*`. `std.url` parses URLs, not a bare `Host` header value.
- `prefers_stream` and `quality`: `mcp.http`'s `Accept` parser is private and answers "acceptable", not "ranked first"; `pkg/http` has none.
- SEP-2243: the annotations and the client's `Mcp-Param-*` values come from `mcp.client.validate_mcp_headers` and `extract_mcp_headers`. What stays: the server's check of those headers against the body (`check_param_headers`; `mcp.http`'s is private to `mcp.http.Server`), `encode_header_value` and `decode_header_value` (`mcp.client.mcp_name_header` refuses non-ASCII names instead of base64-encoding them, and its value encoder is private), and `stray_header`, which leaves out a tool with an `x-mcp-header` outside a chain of `properties` (`validate_mcp_headers` only walks `properties`).
- SSE framing: `mcp.http.format_sse_message` writes no `id:` or `retry:`, which 2025-11-25 resumption needs.
- `mcpx.status_for`: `mcp.http`'s status mapping is private to `mcp.http.Server`.
- `mcpx.supports_version` and `ASSUMED_VERSION`: `mcp.Version` doesn't know `2025-03-26`, the revision Streamable HTTP assumes without a version header.
- MRTR: `mcpx.InputRequest` (`mcp.InputRequest` has no typed sampling or roots requests) and `input_required_result` (`mcp.encode_input_required` refuses an elicitation schema without `properties`, which `mcpx.elicit`'s schema text allows). `sign_state` and `verify_state`: pkg/mcp leaves `requestState` opaque and doesn't sign it. `mcpx.elicited`: the same code reads 2025-11-25 responses, which `mcp.decode_input_responses` doesn't cover.
- Tasks: `TaskState` and the store (`mcp.tasks.Store` keeps no `inputResponses` by key and isn't shared across sessions and streams; `mcpx.detailed_task` turns a `TaskState` into the `mcp.tasks.DetailedTask` that `encode_detailed_task` and `encode_task_created` write), and `task_method` (`mcp.tasks.parse_request` needs an `mcp.RawRequest`, whose `CallId` only `mcp.Session` creates).
- Events: `mcpx.EventType` (`mcp.events.EventType` has no poll interval or check period, and its `mcp.JsonObject` schemas can't default in a struct literal); request parsing (`mcp.events.parse_request` needs an `mcp.RawRequest` and refuses 2025 sessions, which ChatGPT's dialect uses); result and notification encoding (`mcp.events`'s encoders are private or reachable only through `mcp.Session`); `mcpx.EventOccurrence` (its `data` is the JSON text a check function returns; `mcp.events.Occurrence` holds an `mcp.JsonObject`, and its encoder is private); TTL and heartbeat bounds (`mcp.events` only parses them); `mcpx.webhook_signature`'s joining of several secrets (`sign_webhook` signs with one); the 200-byte cap in `mcpx.header_safe_id` (`is_valid_webhook_id` has none); `CHATGPT_CALLBACK_ENDPOINT_ERROR` (no such code in `mcp.events`); webhook delivery, retries and URL checks (`mcp.events` leaves I/O and policy to the caller, and its URL check is private).
- Skills: `mcpx.check_skill_name` and the description rule (`mcp.skills.validate_skill` checks neither the Agent Skills charset and length nor the 1024-character, non-blank description); skill URI checks (`mcp.skills` refuses spaces, non-ASCII and bare `%` in file names, which GitHub repos hold); the server handlers (`mcp.skills.handle_request` answers only through `mcp.Session`, and its `Registry` holds entries, not files); the client's `SkillEntry` decoding and file verification (`mcp.skills.decode_list` and `verify_file` refuse the raw-path URIs mcpx servers write for such file names).
- `mcpx.skill_mime_type`: `std.mime.from_path` has no type for `.py` or `.ts`, and types `.sh` as `application/x-sh`, so skill scripts would be served as blobs instead of text; `mcp.skills` types only `SKILL.md`.
- `mcpx.yaml_json`: `pkg/yaml` and `mcp.skills` don't convert YAML to JSON (`mcp.skills` only compares).
- `mcpx.looks_like_ip`: `std.sys.IpAddr.parse` refuses the `ip:port` entries some proxies write in `X-Forwarded-For`, and `std.sys.SocketAddr.parse` needs brackets around IPv6.
- Client OAuth: `mcpx.as_metadata` (`mcp.oauth.parse_auth_server_metadata` requires `authorization_endpoint` and S256 PKCE, which RFC 8414 lets a `client_credentials`-only server omit) and its 2025-03-26 default-endpoint fallback; `resource_matches` (`parse_protected_resource_metadata` matches exactly; mcpx also accepts the origin or a parent path, but only from that resource's own RFC 9728 well-known URL, which is how Cloudflare's workers-oauth-provider names its origin in `WWW-Authenticate` for an endpoint under it); the `client_credentials` form (`mcp.oauth` encodes only `authorization_code` and `refresh_token`); picking `client_secret_post` from the metadata; the scope choice (`select_scope` has no caller override or `offline_access`, and `merge_scopes` doesn't cap step-ups); `trim_slash` for the issuer comparison; the trusted issuers (`OAuthConfig.authorization_servers`), the https-or-loopback rule for OAuth URLs and the private-address policy for OAuth requests (`mcp.oauth` does no I/O).
- Server auth: `mcpx.resource_metadata` and `resource_metadata_url` (`mcp.oauth` parses Protected Resource Metadata but doesn't encode it, and drops the resource's query from its URL); `mcpx.same_resource` (`mcp.oauth.canonical_resource_uri` doesn't compare, and fails on non-URL audiences; hey3d uses it); `path_of` (`auth.blood`, the route of the metadata URL); `mcpx.authorize`'s `Bearer` parsing (`http.bearer_token` takes a server request, not header text, and can't tell a missing header from a bad one); `quoted` (`std.text.fmt_quoted` writes control bytes as `\xHH`, which isn't an RFC 9110 quoted-string, and `mcp.oauth` has no writer).
- `mcpx.canonical_json`: `std.json` has no canonical encoding; `mcp.events` doesn't derive subscription ids. `mcpx.json_same`: `std.json` has no order-independent equality.
- `mcpx.wall_ms`: the package's times and limits are milliseconds, and `std.time.wall_ns` is nanoseconds; ghskills uses it.
- `mcpx.embed`: Blood can't read files while compiling.

## Spec compliance

- Defaults follow the published MCP revision. A spec MUST is never optional.
- The spec is the truth, not the conformance kit. If they disagree, follow the spec and baseline the check with a comment quoting the spec and naming the kit version.
- Deviations for real clients live in opt-in quirk settings keyed on what identifies the client, each documented in the README and tested.
- Invalid input from a peer is refused one item at a time, not coerced.
- On 2026-07-28 HTTP, closing the connection cancels the request (and frees its place under `max_streams_per_client`). A reset is noticed at once. A clean close (FIN) is noticed only at the next write that fails, within about one `HttpConfig.keep_alive_ms` (15 s by default): since Blood 0.0.26 (anomalyco/blood#7369) pkg/http keeps a `BodyPlan.Worker` route open past the peer's FIN, so `Exchange.on_close` doesn't run until the worker ends or a write fails, and the switch for it (`PeerRead`) is private (still so in 0.0.30). So every SSE stream sends a comment after `keep_alive_ms` of quiet, and a 2026-07-28 request that would answer with JSON answers on an SSE stream once it has taken `keep_alive_ms`. The owner chose this late detection, bounded by the keep-alive writes. A pkg/http opt-in (a route whose FIN ends the request) would restore immediate detection: then go back to it, and keep the keep-alive only for proxies. Tested in `http_transport_tests.blood` (reset, clean close, the switch to SSE) and `clients_tests.blood`.
- Every README code example has a matching test in `readme_tests.blood`.
- The conformance skills and app view live in `fixtures/`; `assets.blood` is generated from them. After changing a fixture, run `blood run mcpx.embed.main -- --namespace mcpx.assets -o assets.blood fixtures/skills fixtures/apps`.

## Testing

Full validation, as CI runs it (Docker running; the client conformance test needs `npx`):

```bash
blood pkg fetch && blood check && blood lint
blood build conformance.client.main -o /tmp/mcp-conformance-client
TESTCONTAINERS_REQUIRED=1 MCP_CONFORMANCE_CLIENT=/tmp/mcp-conformance-client blood test
```

- `blood test` runs everything. The Docker-backed tests (`conformance_tests.blood`, `python_sdk_tests.blood`, `ts_sdk_tests.blood`, `events_interop_tests.blood`) return early without a daemon.
- The conformance kit has no Events scenarios: Events are validated by `events_*tests.blood`, `webhook_tests.blood`, `client_events_tests.blood`, and the other SDKs' Events clients in `events_interop_tests.blood` and `ts_sdk_tests.blood`. The interop probes in `fixtures/events-interop` are zio-http-mcp's.
- The conformance kit versions are `KIT_VERSION` (2025-11-25) and `MODERN_KIT_VERSION` (2026-07-28, extensions) in `conformance_tests.blood`; each image is `blood-mcp-conformance:<version>`, built on first use. Fixture names are fixed by the kit: read a scenario's source in the kit before changing one.
- Extension scenarios (`tasks-*`, `sep-2640-*`) run only with `--force`; the tests name each one.
- `client_conformance_tests.blood` runs the kit's client scenarios with `npx` when `MCP_CONFORMANCE_CLIENT` names a client built with `blood build conformance.client.main`.
- `blood build conformance.server.main -o /tmp/mcp-cs` builds the fixtures as a server on `$PORT`, for running single kit scenarios by hand.
- `blood check` and `blood lint` must stay clean for this package before a commit. `blood-lint.json` allows
  `unwired_export`: the conformance mains make lint treat this library as a binary, and its public API is
  the product. It also allows `sleep_in_test`: the tests that sleep poll for another task's output or
  wait out real connection timeouts, which a test clock would skip.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Hostile input

Reviewed adversarially in 2027-01 (`adversarial_tests.blood` and `adversarial_{client,server,state}_tests.blood` hold the regressions). What the next change must keep:

- Never slice a `str` at a fixed byte offset taken from a peer's text (`Authorization`, `Accept`, URLs): check `is_char_boundary` first. A split character is a hard `utf8_boundary` trap that takes down a worker or the reactor.
- `WebhookConfig.pre_verified` entries match at a URL boundary (`/`, `?`, `#` or the end), never as a bare string prefix.
- A skill file URI from a server has no `.` or `..` segment (also a trailing one) and no backslash.
- Webhook callbacks never follow redirects, and pkg/http's address filter (private, loopback, link-local, metadata) stays on; `allow_private` and `allow_http` default to false.
- Secrets and MACs compare with `std.crypto.ct_eq`; a webhook secret is never logged. Log lines show a callback URL as scheme and host (`mcpx.callback_shown`) and a subscription's argument names, never their values.
- `X-Request-ID` reaches handlers (`mcpx.Ctx.http_request_id`, `mcpx.EventRequest.http_request_id`) and log lines (`request_id`) only through `mcpx.request_id_of`, which passes Heroku's form and nothing else.
- Tasks that expire without being polled are swept when a new task is stored. Tasks are capped (`Server.max_tasks`, `max_tasks_per_client`) and bound to their principal.
- A client secret goes only to an issuer in `OAuthConfig.authorization_servers` (`"*"` is for tests and the conformance client). OAuth URLs are https or loopback http. OAuth requests reach private addresses only when the MCP server is local or the issuer is listed by name. Peer bodies quoted in `ClientError` are cut at 512 bytes.
- `ClientConfig.timeout_ms` bounds every request exchange; the SSE `retry` the client honors and `nextPollMs` are capped.
- `requestState`'s MAC covers the caller, method, target and issue time, and expires after `Server.request_state_ttl_ms`.
- The stream-runner queue is bounded (`HttpConfig.max_queued_jobs`; full answers 503 and undoes the request's stream), and so are a session's streams (`SessionLimits.max_streams`). A 2026-07-28 job whose client has gone is dropped before its handler runs.
- With `auth`, `check_head` refuses a request without a Bearer `Authorization` before its body is read.
- `initialize` at `max_sessions` evicts only a session of the same client, else answers 503. `max_sessions_each` (off by default) caps one client's sessions, so that one can't hold all of `max_sessions`.
- Introspection answers are cached only under the token's SHA-256, and at most `IntrospectionConfig.max_concurrent` calls run at once.
- Webhook workers take turns between clients, with at most `WebhookConfig.max_in_flight_per_host` POSTs on one host.

Still open (areas only; the details are in a private issue): the HTTP server can't tell anonymous clients apart without a principal or trusted proxy (pkg/http 0.0.30 exposes no peer address), so they share one key for `max_streams_per_client` and `max_sessions` eviction; several bookkeeping maps are unbounded; the findings rated low.
