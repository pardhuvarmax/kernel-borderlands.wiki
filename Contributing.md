# Contributing

Practical mechanics for contributing to Kernel Borderlands. Canonical: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `docs/development/git-authorship.md`.

## Before you start

1. Set up your environment: [Getting Started](Getting-Started).
2. Read [Architecture](Architecture) to see where the change fits, and the design invariants there.
3. **Read the relevant `docs/` first.** Precedence when sources disagree: `docs/specifications/` → `docs/architecture/` → `docs/development/` → `docs/features/` → source code → general knowledge. If implementation and documentation disagree, **do not guess**: explain the discrepancy and ask the owner ([Team](Team)).
4. Touching the C ↔ Go boundary? Read [Wire Protocol](Wire-Protocol) and [Event Contract](Event-Contract) first.
5. Prefer the smallest correct change; avoid unrelated refactors; preserve public interfaces (wire formats, config schemas, CLI behaviour, IPC contracts) unless explicitly changing them.

## Workflow

1. **Issue first.** Have an open issue; for architectural changes comment or submit an ADR draft (`docs/development/adr/`) before writing code.
2. **Branch from `main`:** `feat/…`, `fix/…`, `docs/…`, `refactor/…`.
3. **Implement and test** (below).
4. **Update docs** that your change touches (specification, architecture, feature doc) and **add a `CHANGELOG.md` entry** naming the developer.
5. **Open a PR:** problem, implementation, linked issue; it must build and pass the suites.

## Filing issues

Use the issue templates: **Bug report** (steps, expected vs actual, environment; kernel version and distro matter, see [Cross-Kernel Portability](Cross-Kernel-Portability)) or **Feature request** (problem, proposal, alternatives). Report vulnerabilities **privately** ([Security Model](Security-Model#reporting-vulnerabilities)).

## Standards by subsystem

| Subsystem | Test | Standards |
|---|---|---|
| **kb-core** (C, eBPF) | `cd kb-core && make && ./tests/test_behavior` | verifier-safe (bounded loops, bounds-checked access, `#pragma unroll`); CO-RE only; shared structs `__attribute__((packed))`; rule changes need `test_behavior.c` cases; measure overhead when adding hooks |
| **kb-control-plane** (Go) | `go test -v -count=1 ./...` | Go wire structs byte-aligned with C; concurrency-safe (telemetry is concurrent); wire changes need `wire_test.go` |
| **kb-checker** (Rust) | `cargo test` | stateless, no network, no panics in monitor loops; new checks ship with a threat-model scenario in `event_sets/` |
| **kb-aads** (Python) | `pytest` | PEP 484 type hints; IPC paths must stay lightweight; never feed labels to models |
| **kb-tui** (Rust) | `cargo build --release` | ratatui/tonic; keep the demo mode honest |
| **kb-dashboard** (TS) | `npm run build` | keep SSE/REST contract with `kbd` |
| **kbctl / kb-mcp** (Go) | `go build -o kbctl .` | all state changes via gated gRPC |
| **attack-lab** | `python -m pytest scripts/attack-lab/tests` | loopback only; labels are targets, never features |

No change is accepted without verification: unit tests for new libraries/parsers/state transitions, integration checks across sensor ↔ `kbd` ↔ IPC, and performance measurement for new tracepoints/LSM hooks.

## Wire and contract changes

If you change a packed struct, a `msg_type`, or any `KBEvent`/schema field:

1. **New message type, same layouts:** additive; keep `KB_WIRE_VERSION`; old receivers must ignore unknown types.
2. **Changed layout or meaning:** bump `KB_WIRE_VERSION` on **both** the C side (`kb_bridge.h`) and Go (`wire.go`).
3. Derive sizes from `sizeof()` (add a `_Static_assert`); never hand-count.
4. Update `wire_test.go` and add a round-trip test for each new field.
5. Update [Wire Protocol](Wire-Protocol) / `docs/development/core-control/wire-protocol.md` and `kbd-contracts.md`.
6. Feature-schema changes bump `SCHEMA_VERSION` ([Feature Schema](Feature-Schema)).
7. Cross-post to the `kb-core` and `kb-control-plane` owners; this boundary has drifted silently before.

## Commit authorship

The working copy is sometimes shared, so **never change `user.name`/`user.email`**. Set the author per commit:

```bash
git commit --author="Name <id+handle@users.noreply.github.com>" -m "message"
```
`/etc/bash.bashrc` provides aliases that set both author and committer so GitHub does not show "X authored and Y committed", e.g. `git-commit-pardhu -m "…"`, `git-commit-rupa -m "…"`. Do not push unless asked. See `docs/development/git-authorship.md`.

## Changelog

`CHANGELOG.md` records every notable change (newest first, grouped Added / Changed / Fixed / Removed) with the developer's name and the files touched. Be specific about **what was measured**, not just what was changed; this project's changelog doubles as its lab notebook.

## Documentation

`docs/` is canonical and evolves with the code. If a PR changes a public API, schema, IPC protocol or wire contract, update the matching file under `docs/specifications/` or `docs/architecture/`. Architectural changes need an ADR first. Wiki edits: [Maintaining the Wiki](Maintaining-The-Wiki).

## Code of Conduct

Contributor Covenant v2.0 (`CODE_OF_CONDUCT.md`). Report concerns to the maintainers (`teamkbdevelopers@gmail.com`).

## License

**GNU General Public License v3.0** (`LICENSE`). (Earlier wiki text said AGPLv3; that was wrong.) Contributions are accepted under GPL-3.0. Note the BPF programs may carry their own SPDX header (for example `GPL-2.0` in some `kb-core` sources, as required for GPL-only kernel helpers); keep headers consistent with the file you edit. LID-DS is a separate GPL-3.0 project and must never be copied into this repository.

## Related

[Team](Team) · [Getting Started](Getting-Started) · [Documentation Map](Documentation-Map)
