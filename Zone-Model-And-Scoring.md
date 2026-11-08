# Zone Model and Scoring

Every tracked process has **one behavioural state** and, derived from it, **one of three zones**. A *transition*, not an individual syscall, is the unit of analysis.

> **Important correction.** Older material (including earlier versions of this wiki and the project site) says "score ≥ 75 means BORDERLANDS". That is **not** how it works. Per the system specification (§5.C and invariant §15.A), the Behavioral Risk Score is **advisory only** and *never* triggers a zone transition. Zones change **only** on behaviour-engine state transitions driven by rule and sequence matches. The score is kept for trends, visualisation and as a model feature.

## States and zones

The engine tracks seven ordered states and maps them to the three zones that `kbd`, the operator interfaces and the wire format use.

| Behaviour state | Zone (`kb_zone_t`) | Value on the wire |
|---|---|---|
| `SAFE` | **SAFE** | 0 |
| `OBSERVED` | **SAFE** | 0 |
| `SUSPICIOUS` | **SUSPICIOUS** | 1 |
| `RECOVERING` | **SUSPICIOUS** | 1 |
| `BORDERLANDS` | **BORDERLANDS** | 2 |
| `COMPROMISED` | **BORDERLANDS** | 2 |
| `CONTAINED` | **BORDERLANDS** | 2 |

The mapping is `map_state_to_zone()` in `kb-core/userspace/sensor/kbd_sensor.c`. If the mapped zone changes, the sensor emits a `zone_transition` frame to `kbd`.

```mermaid
stateDiagram-v2
    [*] --> SAFE
    SAFE --> OBSERVED: first anomaly, outbound connect, privilege change, high syscall entropy
    OBSERVED --> SUSPICIOUS: 3+ anomalies, privilege+network, credential file access, anon exec, shell spawn
    SUSPICIOUS --> BORDERLANDS: RWX abuse, ptrace injection, C2 port, connect burst
    SAFE --> BORDERLANDS: cross-process memory write (direct)
    BORDERLANDS --> COMPROMISED: reverse shell chain, injection chain, escalation then exfil
    SAFE --> COMPROMISED: known IOC sequence (direct)
    COMPROMISED --> CONTAINED: operator or agent containment
```

State order is enforced one step at a time to prevent evasion. Only rules that declare a source state two or more levels below their target are exempt (`known_ioc_sequence`, `proc_mem_write_borderlands`). Full rule table: [Behavior Engine](Behavior-Engine).

## What each zone means operationally

| Zone | Meaning | What KB does |
|---|---|---|
| **SAFE** | Starting state; telemetry and evidence are collected for every process | Nothing restrictive |
| **SUSPICIOUS** | Rules matched a pattern worth attention | Visible in every console; the swarm's Patroller escalates the PID to a Hunter; sensitive-file reads by a *contained* process are blocked |
| **BORDERLANDS** | A critical chain matched | `kbd` raises a `BORDERLANDS_ENTRY` alert and throttles the process automatically (CGROUP level). A kill happens **only** where `policy.yaml` opts that process name in with `auto_terminate: true` |

Automatic containment can be suppressed per process name by the [allowlist](Configuration-Reference#allowlistyaml), and globally by `KB_OBSERVE_ONLY=1` (see [Operations Runbook](Operations-Runbook#observe-only-mode)). The zone change is still recorded and audited either way.

## The advisory score

The score summarises six dimensions, each 0 to 100, with fixed weights (defined in `kb-core/userspace/behavior/kb_scoring.c`):

| Index | Dimension | Weight | Evidence it summarises |
|---|---|---|---|
| 0 | `KB_DIM_PROCESS` | 20% | exec/exit lineage, bursts |
| 1 | `KB_DIM_SYSCALL` | 25% | windowed syscall-distribution entropy |
| 2 | `KB_DIM_PRIVILEGE` | 20% | uid/gid/capability transitions |
| 3 | `KB_DIM_FILE` | 10% | sensitive file access |
| 4 | `KB_DIM_NETWORK` | 10% | connect/bind activity |
| 5 | `KB_DIM_MEMORY` | 15% | RWX and anonymous executable mappings, W^X transitions |

```
composite = Σ weight[i] × dim_score[i]
ema_t     = α × composite_t + (1 − α) × ema_{t−1}        α = 0.3  (KB_EMA_ALPHA)
```

- **Windowed vs lifetime entropy.** The syscall dimension uses *windowed* entropy (smoothed deltas since the last scan: "unusual right now"). A *lifetime* entropy is also sent (`syscall_entropy_lifetime`) but is advisory history and never feeds the composite.
- **Syscall scoring is periodic.** The syscall dimension is not scored from the per-event path; it comes from a periodic entropy scan.
- **Thresholds 40 and 75** appear in `policy.yaml` (`defaults.suspicious`, `defaults.borderlands`) and in dashboards as colour bands. They do not drive zone classification. Per-process-name `suspicious`/`borderlands` values are parsed from policy, but the per-name fields `kbd` actually acts on today are `auto_terminate` and `auto_namespace_on_exfil_beacon`.

## PID reuse

Every `zone_transition` carries `start_time_ns`. Before containing or killing, `kbd` compares it with its L1 record: a mismatch means the PID was recycled since the transition was computed, so enforcement is **skipped and logged**. Unknown PIDs *fail open* by design (documented, not accidental). See [Storage and Audit](Storage-And-Audit).

## Where to look in code

| Topic | File |
|---|---|
| Dimension weights, EMA | `kb-core/userspace/behavior/kb_scoring.c`, `include/kb_scoring.h` |
| State machine | `kb-core/userspace/behavior/kb_behavior.c`, `include/kb_behavior.h` |
| Rules engine | `kb-core/userspace/behavior/kb_rules.c`, `kb-control-plane/config/rules.yaml` |
| State → zone mapping | `kb-core/userspace/sensor/kbd_sensor.c` (`map_state_to_zone`) |
| Go-side use of zones | `kb-control-plane/internal/controlplane/controlplane.go` |

## Related

[Behavior Engine](Behavior-Engine) · [Containment Model](Containment-Model) · [Wire Protocol](Wire-Protocol) · [Evaluation Results](Evaluation-Results)
