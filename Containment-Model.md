# Containment Model

Containment is how KB *acts* on a process. It is a **per-process level (0 to 4)** stored in a kernel map (`contained_pids_map`) and **enforced by BPF-LSM hooks on the process's next operation**. Two authorisation gates (CPM, then CWP) sit in front of the map write. `TERMINATE` additionally needs the sensor's acknowledgement.

> Sources: `docs/features/CPM.md`, `CWP.md`, `gap-work.md`, `docs/development/core-control/wire-protocol.md` (msg types 5 and 10), `docs/architecture/enabling-bpf-lsm.md`.

## The five levels

| Level | Name | Effect | Reversible |
|---|---|---|---|
| 0 | `NONE` | Observed only | n/a |
| 1 | `CGROUP` | cgroup v2 resource throttle | yes |
| 2 | `SECCOMP` | The process is denied `exec`, network `connect` and `bind`, and opening sensitive files (`-EACCES` from the LSM hooks) | yes |
| 3 | `NAMESPACE` | Everything in level 2, plus **every** file open and any new executable memory (`file_mprotect`) is denied | yes |
| 4 | `TERMINATE` | Everything above, then `SIGKILL` through a pinned pidfd | **no** |

Level names are historical: levels 2 and 3 are enforced by BPF-LSM hooks, not by libseccomp or `setns`. **Releasing** a process (setting level 0) is never gated.

## Enforcing hooks

| LSM hook | What it denies for a contained PID |
|---|---|
| `lsm/bprm_check_security` | new executions (level ≥ 2) |
| `lsm/socket_connect`, `lsm/socket_bind` | network connect and bind (level ≥ 2) |
| `lsm/file_open` | opening sensitive paths (level ≥ 2); every open (level ≥ 3) |
| `lsm/file_mprotect` | making memory executable (level ≥ 3) |

**Key property: containment-scoped, not blanket.** Reads of tracked paths (`/etc/shadow`, `/etc/sudoers`, `/root/.ssh/`, plus operator additions) are *always* flagged for scoring in every process. The hard `-EACCES` applies **only** to a process already in containment at level ≥ 2. An earlier build blocked every process unconditionally and locked out `sudo` and PAM on the first live test ([Release History: the 2026-07-17 incident](Release-History#lessons-the-sudopam-lockout-2026-07-17)).

If BPF-LSM is not available, the sensor probes at start-up and runs **telemetry-only**; levels 2+ cannot enforce. See [Cross-Kernel Portability](Cross-Kernel-Portability) and `docs/architecture/enabling-bpf-lsm.md`.

## Who can request containment

| Source | Path | Notes |
|---|---|---|
| **Automatic, policy** | `kbd` on entry to BORDERLANDS | applies the **CGROUP** throttle; never a kill by default |
| **Automatic, opt-in kill** | `policy.yaml: auto_terminate: true` for a process name | the only automatic route to TERMINATE |
| **Automatic, opt-in namespace** | `policy.yaml: auto_namespace_on_exfil_beacon: true` | when the beacon detector flags a process ([details](Exfiltration-And-Beacon-Detection)) |
| **Operator** | `kbctl process isolate`, TUI and dashboard actions (`/api/isolate`, `/api/kill`, `/api/restore`; the dashboard's mutating calls need the API token). `kb-mcp` is read-only today | audited; the TUI asks for confirmation |
| **Agent** | `SubmitAgentDecision` over `kba.sock` | gated: allowlisted identity, rate limit, `kbd`'s own CPM/CWP copy, and confidence ≥ **0.85** for TERMINATE |

## The pipeline

```mermaid
flowchart TD
    R["Containment request (policy, operator or agent)"] --> K["kbd: validate, own CPM/CWP gates, audit"]
    K -->|"containment_cmd (kbct.sock)"| S["Sensor: CPM gate first"]
    S -->|"not rejected"| W["Sensor: CWP gate second"]
    W -->|"not rejected"| M["write contained_pids_map"]
    M --> L["BPF-LSM enforces on the next operation"]
    S -->|"rejected"| X["containment_ack with reject code"]
    W -->|"rejected"| X
    M --> A["containment_ack: applied"]
```

- **CPM first, CWP second, by design**: CPM is structural and cannot be overridden by policy, so a mis-scoped CWP entry (for example protecting `/usr/bin/*`) can never defeat CPM's protection of PID 1, kernel threads and KB itself. See [CPM and CWP](CPM-And-CWP).
- The sensor is the **sole writer** of `contained_pids_map` (`handle_incoming_containment_cmd()` in `kbd_sensor.c`), so that is where the last gate lives.
- Every command receives a **`containment_ack`** (wire msg type 10) with a decision code:

| Code | Meaning |
|---|---|
| 0 `APPLIED` | map entry written (level > 0) or removed (level 0) |
| 1 `REJECT_CPM_KERNEL_THREAD` | kernel thread |
| 2 `REJECT_CPM_PID1` | PID 1 |
| 3 `REJECT_CPM_PROTECTED_PID` | a registered protected PID (includes KB's own) |
| 4 `REJECT_CPM_PROTECTED_EXEC` | a protected executable |
| 5 `REJECT_CWP_PATH` | registered workload, path tier |
| 6 `REJECT_CWP_HASH` | registered workload, SHA-256 identity verified |
| 7 `MAP_UPDATE_FAILED` | gates passed but the BPF map operation failed |

Any other value must be treated as "not applied". `kbd` audits every non-`APPLIED` decision as `CONTAINMENT_REFUSED_BY_SENSOR`.

## TERMINATE: the acknowledged kill

A kill is irreversible, so KB never kills on the strength of "the frame was written".

```mermaid
sequenceDiagram
    participant D as kbd
    participant S as Sensor
    D->>D: apply own CPM/CWP gates
    D->>D: pidfd_open(pid), pin the target
    D->>S: containment_cmd level 4
    alt ack = APPLIED within 3 s
        D->>D: SIGKILL via the pidfd
    else refused, or no reply in 3 s
        D->>D: no kill; lock PID out 30 s; audit
    end
```

- The ack is matched on `(pid, level)` (the command has no sequence number); hence the **30 s lock-out** after an unanswered TERMINATE, so a late ack cannot be mistaken for the answer to a newer request.
- A **sensor that predates acks** (or an ack lost in transit) means no kill.
- Acks travel on the **control socket** (`kbct.sock`), not the telemetry socket: under a telemetry flood the telemetry connection's send buffer is full and an ack written there could be delayed or lost.
- Using a pidfd means a recycled PID cannot be killed by mistake.

## Restore path

Level 0 is **not a no-op**: `kbd` sends a level-0 command so the sensor calls `bpf_map_delete_elem()` on `contained_pids_map`. Without that, a dashboard "restore" would update only `kbd`'s own store and leave the PID kernel-contained forever. The restore path checks the return value of the delete (a `gap-work` fix) and has a documented runtime validation procedure (`docs/features/gap-work.md`). Operators release through the dashboard **restore** action (`/api/restore`) or the TUI; `kbctl process isolate` takes `CGROUP | SECCOMP | NAMESPACE | TERMINATE` (check `kbctl process isolate --help` for whether a release option exists in your build).

## Suppression and safe testing

| Mechanism | Effect |
|---|---|
| **Allowlist** (`allowlist.yaml`) | Exempts named, *verified* system binaries from **automatic** containment only. Zone changes are still recorded and audited (`ALLOWLIST_EXEMPT_*`). Honoured only for executables under trusted system directories, root-owned and not group/world-writable, whose basename equals the entry (or exact `path:`). A process cannot exempt itself by renaming its `comm`. |
| **`KB_OBSERVE_ONLY=1`** (on `kbd`) | BORDERLANDS throttle, `auto_terminate` and exfil auto-NAMESPACE become `OBSERVE_ONLY_WOULD_*` audit entries; operator and agent containment still work. Used for [attack-lab captures](Attack-Lab). **Remove afterwards.** |
| **`KB_PROTECTED_COMM`** (env on `kbd`) | Comma-separated command names `kbd`'s own enforcer refuses to contain. Default `systemd,kbd,kbd_sensor,init`. This is `kbd`'s Go-side gate, in addition to the sensor's CPM. |

**Testing rule (from the 2026-07-17 incident):** verify any change to LSM blocking logic by containing a *disposable* test process, never by triggering floor-list checks against the real `/etc/sudoers` or `/etc/shadow` on a machine you still need `sudo` on.

## Related

[CPM and CWP](CPM-And-CWP) · [Wire Protocol](Wire-Protocol) · [Kernel Hook Points](Kernel-Hook-Points) · [Operations Runbook](Operations-Runbook) · [Security Model](Security-Model)
