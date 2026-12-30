This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

The repository is a workspace: the `mcpx` package at the root, and `conformance/`, the conformance server and client programs. They're a package of their own because only a project's own root may wire `std.tasks.PoolTasks`, and `mcpx` is fetched by other projects. Grants live in `workspace.blood`.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` and `blood-skill` MCP servers (in `.mcp.json` and `.kiro/settings/mcp.json`). Read the relevant ones before working.

## Dependencies

blood-testcontainers comes from GitHub (`.Git`, branch `main`, pinned by `package.lock`). After
a change there is pushed, run `blood pkg update testcontainers` here.

`pkg/mcp` and `pkg/jsonrpc` come with Blood. This package only adds to them: use their types, errors, versions, encoders and line framer, and when a Blood release covers something here, delete it. `pkg/mcp`'s `mcp.Session` isn't the server core because it holds one connection and has no server-to-client requests, input rounds, subscriptions, tasks or `_meta` on results: check again on each release.

## Exceptions

What stays after comparing this package with Blood 0.0.27's `std.sig` and `pkg.sig`:

- `mcpx.Tool`, `Resource`, `ResourceContents`, `Content`, `CallToolResult`, `PromptMessage`, `GetPromptResult` and `Role`: `pkg/mcp`'s types have no `_meta` or `execution`, and `mcp.Content` and `mcp.Role` don't derive `std.Json`.
- `mcpx.skill_mime_type`: `std.mime.from_path` has no type for `.py` or `.ts`, and types `.sh` as `application/x-sh`, so skill scripts would be served as blobs instead of text.
- `mcpx.looks_like_ip`: `std.sys.IpAddr.parse` refuses the `ip:port` entries some proxies write in `X-Forwarded-For`.
- `mcpx.host_of_authority`: `std.url` parses URLs, not a bare `Host` header value.
- `origin_of`, `path_of` and `trim_slash` (`oauth.blood`, `auth.blood`): the well-known metadata URLs are spliced from the URL's own text, and `std.url.Url` normalizes it (lower-case host, no default port), so its origin isn't a prefix of the URL.
- `mcpx.authorize`'s `Bearer` parsing: `http.bearer_token` takes a server request, not header text, and can't tell a missing header from a bad one.
- `mcpx.canonical_json` and `mcpx.json_same`: `std.json` has no canonical encoding and no order-independent equality.
- `mcpx.challenge_param` and `quality`: `pkg/http` parses neither `WWW-Authenticate` parameters nor `Accept` q-values.
- `mcpx.yaml_json`: `pkg/yaml` doesn't convert to JSON.
- `mcpx.wall_ms`: the package's times and limits are milliseconds, and `std.time.wall_ns` is nanoseconds; ghskills uses it.
- `quoted` (`auth.blood`): `std.text.fmt_quoted` writes control bytes as `\xHH`, which isn't an RFC 9110 quoted-string.
- `query_params` (`oauth.blood`): `http.parse_query_pairs` fails the whole query on one malformed escape; this drops only that parameter.
- `mcpx.embed`: Blood can't read files while compiling.

## Spec compliance

- Defaults follow the published MCP revision. A spec MUST is never optional.
- The spec is the truth, not the conformance kit. If they disagree, follow the spec and baseline the check with a comment quoting the spec and naming the kit version.
- Deviations for real clients live in opt-in quirk settings keyed on what identifies the client, each documented in the README and tested.
- Invalid input from a peer is refused one item at a time, not coerced.
- On 2026-07-28 HTTP, closing the connection cancels the request (and frees its place under `max_streams_per_client`). A reset is noticed at once. A clean close (FIN) is noticed only at the next write that fails, within about one `HttpConfig.keep_alive_ms` (15 s by default): since Blood 0.0.26 (anomalyco/blood#7369) pkg/http keeps a `BodyPlan.Worker` route open past the peer's FIN, so `Exchange.on_close` doesn't run until the worker ends or a write fails, and the switch for it (`PeerRead`) is private (still so in 0.0.27). So every SSE stream sends a comment after `keep_alive_ms` of quiet, and a 2026-07-28 request that would answer with JSON answers on an SSE stream once it has taken `keep_alive_ms`. The owner chose this late detection, bounded by the keep-alive writes. A pkg/http opt-in (a route whose FIN ends the request) would restore immediate detection: then go back to it, and keep the keep-alive only for proxies. Tested in `http_transport_tests.blood` (reset, clean close, the switch to SSE) and `clients_tests.blood`.
- Every README code example has a matching test in `readme_tests.blood`.
- The conformance skills and app view live in `fixtures/`; `assets.blood` is generated from them. After changing a fixture, run `blood run mcpx.embed.main -- --namespace mcpx.assets -o assets.blood fixtures/skills fixtures/apps`.

## Testing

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
