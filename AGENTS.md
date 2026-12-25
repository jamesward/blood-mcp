This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

The repository is a workspace: the `mcp` package at the root, and `conformance/`, the conformance server and client programs. They're a package of their own because only a project's own root may wire `std.tasks.PoolTasks`, and `mcp` is fetched by other projects. Grants live in `workspace.blood`.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the `skills` MCP server (in `.mcp.json` and `.kiro/settings/mcp.json`), which serves the `blood` Skill at the version of the `toolchain:` pin. Read the relevant ones before working.

## Dependencies

blood-testcontainers comes from GitHub (`.Git`, branch `main`, pinned by `package.lock`). After
a change there is pushed, run `blood pkg update testcontainers` here.

## Spec compliance

- Defaults follow the published MCP revision. A spec MUST is never optional.
- The spec is the truth, not the conformance kit. If they disagree, follow the spec and baseline the check with a comment quoting the spec and naming the kit version.
- Deviations for real clients live in opt-in quirk settings keyed on what identifies the client, each documented in the README and tested.
- Invalid input from a peer is refused one item at a time, not coerced.
- Every README code example has a matching test in `readme_tests.blood`.
- The conformance skills and app view live in `fixtures/`; `assets.blood` is generated from them. After changing a fixture, run `blood run mcp.embed.main -- --namespace mcp.assets -o assets.blood fixtures/skills fixtures/apps`.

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
