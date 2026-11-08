# Architecture

Kernel Borderlands is built in **four strict layers**. Each layer talks only to its neighbours, over Unix domain sockets, which limits the blast radius if a component fails. The AADS layer is **optional and advisory**: the sensor and `kbd` keep enforcing without it. A fifth, independent component, `kb-checker`, watches the others.

> Canonical sources: [`docs/specifications/kernel_borderlands_specification.md`](https://github.com/pardhuvarmax/kernel-borderlands/blob/main/docs/specifications/kernel_borderlands_specification.md), `docs/architecture/`. This page is a guided summary.

## The four layers

```
┌────────────────────────────────────────────────────────────┐
│ Layer 4  Operator interface   kbctl · kb-tui · dashboard · kb-mcp │  Go · Rust · TS
├────────────────────────────────────────────────────────────┤
│ Layer 3  AADS (optional, advisory)   Judge · Jury · Executor + swarm │  Python · Ray
├────────────────────────────────────────────────────────────┤
│ Layer 2  Control plane   kbd: store · policy · gRPC · HTTP/SSE · audit │  Go
├────────────────────────────────────────────────────────────┤
│ Layer 1  Sensor (Ring 0)   eBPF CO-RE · BPF-LSM · behaviour engine │  C
└────────────────────────────────────────────────────────────┘
              kb-checker (Rust): independent watchdog, held down in 1.1
```

| Layer | Component | What it owns | Wiki |
|---|---|---|---|
| 1 | `kb-core` → `kbd_sensor` | Hooks, evidence, scoring, state machine, containment map, CPM/CWP gates, the actual enforcement (LSM) | [kb-core](kb-core) |
| 2 | `kb-control-plane` → `kbd` | State (L1/L2), policy, rules compilation, gRPC (13 calls), HTTP/SSE, beacon detector, TERMINATE protocol, audit chain | [kb-control-plane](kb-control-plane) |
| 3 | `kb-aads` | Live agent pipeline, consensus, learned-policy training | [kb-aads](kb-aads) |
| 4 | `kb-op/*` | Human and tool access: shell, SSH console, browser, MCP | [Operator Interfaces](Operator-Interfaces) |
| side | `kb-checker` | Bytecode/map/liveness audits, self-healing, last-resort containment | [kb-checker](kb-checker) |

## End-to-end data flow

```mermaid
sequenceDiagram
    participant Kern as Kernel
    participant S as kbd_sensor (C)
    participant D as kbd (Go)
    participant A as kb-aads (Python)
    participant O as Operator
    Kern->>S: tracepoints, kprobes, uprobes, LSM hooks
    S->>S: evidence flags, 6 dimension scores, 19 rules, state machine
    S->>D: process_state, zone_transition, net_flow, counters (kbd.sock)
    D->>D: L1 cache, async L2 SQLite, policy, beacon detector, audit
    D-->>O: StreamEvents / StreamAlerts, HTTP SSE
    D-->>A: StreamEvents (kba.sock)
    A->>D: SubmitAgentDecision (recommendation)
    D->>S: containment_cmd with level (kbct.sock)
    S->>S: CPM + CWP gates, write contained_pids_map
    S-->>D: containment_ack (applied or refused)
    D->>D: on TERMINATE + applied: pidfd SIGKILL
```

1. **Observe.** eBPF programs run in the kernel and are checked by the verifier. They emit compact events through a ring buffer (a perf-buffer fallback exists at build time) behind a token-bucket rate limiter and a self-filter. See [Kernel Hook Points](Kernel-Hook-Points).
2. **Score and classify (in the sensor).** Userspace code in `kb-core` accumulates a 64-bit evidence mask and a bounded event history per process, computes six advisory dimension scores, evaluates rules, and moves the process through a state machine. See [Behavior Engine](Behavior-Engine).
3. **Report.** A zone transition or periodic process state is sent to `kbd` over `kbd.sock`. Frames carry magic, version, and a `start_time_ns` PID-reuse guard. See [Wire Protocol](Wire-Protocol).
4. **Decide and persist.** `kbd` keeps hot state in an L1 `sync.Map`, writes behind to SQLite (L2), applies policy, and appends every decision to a SHA-256 hash chain. See [Storage and Audit](Storage-And-Audit).
5. **Contain.** A level (0 to 4) is sent back on `kbct.sock`. The sensor runs the **CPM** and **CWP** gates, then writes `contained_pids_map`; BPF-LSM hooks enforce on the process's next operation. See [Containment Model](Containment-Model) and [CPM and CWP](CPM-And-CWP).
6. **Advise (optional).** AADS reads the event stream and may submit a decision. `kbd` checks identity, its own copy of the gates and a 0.85 confidence bar for TERMINATE before acting. See [kb-aads](kb-aads).

## Design invariants

These are load-bearing. Changing one needs a design discussion and an ADR ([Contributing](Contributing)).

| Invariant | Meaning |
|---|---|
| **Zones come from the state machine, not the score** | The 0 to 100 score is advisory. `s->zone` is set only by behaviour-engine state transitions; never classify zones inside `kb_scoring.c`. See [Zone Model and Scoring](Zone-Model-And-Scoring). |
| **Enforcement is deterministic** | Agent recommendations never enforce on their own. AADS off means enforcement continues. |
| **No enforcement decision waits on disk** | L1 serves everything enforcement reads; L2 is write-behind. See [Storage and Audit](Storage-And-Audit). |
| **TERMINATE needs an acknowledgement** | `kbd` kills only after the sensor reports `applied` for that PID, and a 3 s silence means no kill. |
| **PID reuse is guarded** | Frames carry `start_time_ns`; a mismatch means the PID was recycled and enforcement is skipped and logged. |
| **Telemetry and control are separate sockets** | `kbd.sock` (sensor → Go) and `kbct.sock` (Go → sensor) are split so a telemetry burst cannot stall containment delivery. |
| **UDS only, loopback only** | No TCP fallback anywhere. HTTP binds `127.0.0.1`; the only other network service is the operator `sshd` on 2222. |
| **Shared structs are byte-identical** | Packed C and Go layouts (`ProcessState` 128 B, `ZoneTransition` 40 B, `kb_wire_attack_rule` 220 B) change together, with a wire version bump when incompatible. |
| **`kb-checker` stays stateless and network-free** | A security design invariant, not a style choice. |

## Where each concern lives

| Concern | Where |
|---|---|
| Rule definitions | `kb-control-plane/config/rules.yaml` → compiled by `kbd`, pushed to the sensor at connect time |
| Policy (thresholds, auto-terminate, known destinations, extra sensitive paths) | `policy.yaml`, see [Configuration Reference](Configuration-Reference) |
| Protected workloads | `workloads.yaml` (optionally signed), see [CPM and CWP](CPM-And-CWP) |
| Learned policies | `kb-aads/marl`, gated by the [Feature Schema](Feature-Schema) |
| Operator access | [Operator Interfaces](Operator-Interfaces) |

## Related

[Sockets and Boot Sequence](Sockets-And-Boot-Sequence) · [Security Model](Security-Model) · [Cross-Kernel Portability](Cross-Kernel-Portability)
