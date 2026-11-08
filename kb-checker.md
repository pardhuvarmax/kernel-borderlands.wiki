# kb-checker: the safety and integrity watchdog

**Language:** Rust · **Owner:** Pardhu Varma · **Collaborator:** Tejaswini. README: `kb-checker/README.md`; spec: `docs/specifications/safety_integrity_design_spec.md`.

> **Status: held down in release 1.1.** `kb-checker` is under maintenance and repairs and is **kept down by decision** (2026-10-27) while its repair and the boot gate are finished. Nothing starts it; `kbctl up` skips it; do not create `/etc/kb/checker.enabled`. Everything below describes the design and what exists in code, not what a default install runs. See [Sockets and Boot Sequence](Sockets-And-Boot-Sequence#intended-design-with-kb-checker-when-enabled).

## Design: KISS, as a security invariant

Complexity is the enemy of security, so the watchdog follows four rules. **These are not style preferences; do not add persistent state or network listeners.**

1. **Zero runtime state.** No database, no logs it depends on, no memory of past iterations. Every pass re-queries the truth (kernel memory and local sockets).
2. **Delegate to the OS.** `systemctl` for service control, POSIX `flock` for single-instance, `iptables` for quarantine.
3. **No network footprint.** UDS only (`kba.sock` as a client, `kbc.sock` to serve diagnostics).
4. **Separate from what it watches**, so an application-level bug in `kbd` or the swarm cannot crash or bypass it.

## Checks

| Check | What | Interval |
|---|---|---|
| eBPF JIT signature audit | hashes loaded sensor bytecode (SHA-256) against `/etc/kb/ebpf_policies.json`; if JIT reads are blocked it warns and falls back to hook-presence validation | 1 min |
| BPF map integrity | compares the containment map with `kbd`'s record and **self-heals** mismatches | scheduled |
| Hook liveness | spawns a test process (`/bin/true`) and requires the event on the stream within 3 s | boot + scheduled |
| Hook performance | average hook latency, expected under 500 ns | scheduled |
| `kbd` gRPC health | `kba.sock` connection loop | 5 s |
| Ray swarm audit | REST against the Ray dashboard on localhost:8265 | 30 s |

## Tampering Containment Protocol (fail closed)

```
JIT signature mismatch ─► emergency halt
map tampering          ─► systemctl stop kb-sensor
stop fails             ─► 1. SIGKILL userspace
kill fails             ─► 2. detach bpftool links
detach fails           ─► 3. iptables network drop
```

A pass at boot releases the systemd gate so the swarm can start; a failure keeps `kbagents` from starting. This fail-closed behaviour is exactly why it is held down: a missing dependency could kill the sensor and firewall the host.

## Layout

```
kb-checker/
├── src/integrity/       eBPF signature audits, hook liveness, self-healing maps
├── src/service_check/   gRPC health loops, Ray REST audits
├── src/report/          systemd recovery and 3-layer quarantine
├── src/grpc/            diagnostic server on /run/kb/kbc.sock
├── proto/               status and control-plane check contracts
├── event_sets/          JSON threat-simulation scenarios
└── tests/               UDS health integration tests
```

## Commands

```bash
cd kb-checker && cargo build --release
./target/release/kb-checker monitor --all          # all loops
./target/release/kb-checker check ebpf             # verify bytecode signatures
./target/release/kb-checker check map              # audit and self-heal map consistency
./target/release/kb-checker check liveness         # end-to-end heartbeat
./target/release/kb-checker check performance      # hook latency
cargo test
```

Running `monitor --all` by hand is a deliberate act; it can trigger the containment protocol.

## What "down" means for you

No bytecode or map integrity audit, no sensor liveness watchdog, and no boot gate for the swarm. Mitigate with `kbctl audit verify`, regular `kbctl status`, and the 30 s sensor summaries. Re-enabling it is a project decision tracked in [Research and Roadmap](Research-And-Roadmap#roadmap).

## Related

[Security Model](Security-Model) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) · [Operations Runbook](Operations-Runbook)
