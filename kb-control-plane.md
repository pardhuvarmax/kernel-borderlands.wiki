# kb-control-plane: the `kbd` daemon

**Language:** Go · **Lead:** Tejaswini · **Collaborator:** Pardhu Varma (security, gRPC). The privileged userland daemon between the sensor and everything above it. README: `kb-control-plane/README.md`; full work catalog (completed work, open gaps, socket map): `docs/development/core-control/control-plane-catalog.md`.

## Responsibilities

| Area | Detail | Page |
|---|---|---|
| Sensor IPC | listens on `kbd.sock`, writes on `kbct.sock`, parses wire v3 | [Wire Protocol](Wire-Protocol) |
| State | L1 `sync.Map` + async L2 SQLite WAL, cold-start restore, `/proc` scrape | [Storage and Audit](Storage-And-Audit) |
| Policy | `policy.yaml`, `rules.yaml` compile and push, `allowlist.yaml`, CWP `workloads.yaml` | [Configuration Reference](Configuration-Reference) |
| Enforcement | CGROUP throttle, level commands, acknowledged TERMINATE via pidfd, Go-side CPM/CWP guard | [Containment Model](Containment-Model) |
| Detection | beacon/exfil detector (entropy + CUSUM), process-tree evidence, destination classification | [Exfiltration and Beacon Detection](Exfiltration-And-Beacon-Detection) |
| APIs | 13 gRPC calls on `kba.sock`; HTTP/SSE on `127.0.0.1:8080` | [API Reference](API-Reference) |
| Audit | SHA-256 hash chain, verify/export | [Storage and Audit](Storage-And-Audit) |
| Modes | `KB_OBSERVE_ONLY=1` observe-only | [Operations Runbook](Operations-Runbook) |

## Layout

```
kb-control-plane/
├── cmd/kbd/                  entry point (Cobra); flags --db --policy --rules --workloads --allowlist --http-addr ...
├── internal/
│   ├── controlplane/         orchestration, gRPC handlers, HTTP/SSE (http.go), tree.go, event fan-out
│   ├── ipc/                  UDS listeners, wire parser, rules.go, cwp.go, sensitive_paths.go, sockets.go
│   ├── store/                L1/L2 store (process.go, schema.go)
│   ├── policy/               YAML policy engine
│   ├── enforcement/          Contain(), acks.go (ack tracker), guard.go (Go-side CPM/CWP gate)
│   ├── detection/            exfil.go: timing entropy + CUSUM
│   ├── audit/                hash-chained logger
│   ├── checkerclient/        client of kb-checker's kbc.sock
│   └── logx/
├── proto/kb.proto            service and messages
├── config/                   policy.yaml, rules.yaml, workloads.yaml, allowlist.yaml
└── tests/
```

## How it behaves

- **Per `process_state`**: update L1, queue L2, join counters/destination/tree evidence, emit a `KBEvent` carrying schema-v7 features.
- **Per `zone_transition`**: verify `start_time_ns` (PID-reuse guard; stale transitions neither enforce nor audit; unknown PIDs fail open by design), record, emit event; on BORDERLANDS raise `BORDERLANDS_ENTRY` and apply the automatic CGROUP throttle unless allowlisted or observe-only.
- **Containment**: gated, sent on `kbct.sock`, waits for the ack ([Containment Model](Containment-Model)).
- **Connect-time**: pushes rules, then sensitive paths, then CWP workloads to each connecting sensor.
- **No SSH server.** Operator SSH is a separate `sshd@kb-operator` instance; `kbd` only records sessions via `RecordSSHSession`.

## Build, run, test

```bash
cd kb-control-plane
go build -o bin/kbd cmd/kbd/main.go
./bin/kbd --db data/state.db --policy config/policy.yaml     # dev run
go test -v -count=1 ./...                                    # in-memory SQLite, no real state
make proto                                                    # needs protoc, protoc-gen-go, protoc-gen-go-grpc
```

Go 1.25+ (toolchain auto-download works). Tests use `:memory:` SQLite. `controlplane_test.go` pins the PID-reuse guard behaviour. Wire changes need a matching `wire_test.go` update.

## Known limitations

- No hot reload for socket paths or HTTP port beyond flags/env; policy and workloads do reload.
- Health-flip recovery is an acknowledged placeholder.
- `GetProcessState`/`ListZone` do not always distinguish "not found" from a zero value.
- The catalog lists further open items (SSH key management / CIS integration); several early items (audit verification, agent identity checks, input throttling) have since been closed. Check the catalog's own changelog before relying on its open-gap list.

## Related

[Architecture](Architecture) · [Storage and Audit](Storage-And-Audit) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence)
