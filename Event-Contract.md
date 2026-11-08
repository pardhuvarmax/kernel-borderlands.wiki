# Event Contract

> **This page replaces an earlier wiki version that described a contract that was never implemented.** The old text listed nine locked `event_type` strings (`process_exec`, `network_connect`, …) with per-type metadata. None of those appear on any wire. The repository corrected its own doc (`docs/architecture/kbd-contracts.md`) after grepping every call site; this page follows that corrected version.

"The event contract" is really **three separate contracts**:

| # | Contract | Where it lives | Carries |
|---|---|---|---|
| 1 | Sensor → `kbd` binary frames | `kbd.sock`, packed structs | [Wire Protocol](Wire-Protocol) |
| 2 | `kbd` → clients `KBEvent` | `kba.sock` gRPC (`StreamEvents`) | what this page documents |
| 3 | `kbd` → clients `Alert` | `kba.sock` gRPC (`StreamAlerts`), HTTP/SSE | alerts, separate from events |

## 1. Inside the sensor: `kb_unified_event.event_type`

A **kb-core-internal** enum used for the sensor's own ring-buffer dispatch and console output. It never crosses the wire to Go as a named field.

| Value | Constant |
|---|---|
| 0 | `KB_EVT_PROCESS_EXEC` |
| 1 | `KB_EVT_PROCESS_EXIT` |
| 2 | `KB_EVT_SYSCALL` (sampled; suppressed from the per-event path, scored via the periodic entropy scan) |
| 3 | `KB_EVT_PRIVILEGE_CHANGE` |
| 4 | `KB_EVT_FILE_ACCESS` |
| 5 | `KB_EVT_NETWORK_CONNECT` |
| 6 | `KB_EVT_NETWORK_BIND` |
| 7 | `KB_EVT_MEMORY_MMAP` |
| 8 | `KB_EVT_MEMORY_MPROTECT` |
| 9 | `KB_EVT_TLS_PLAINTEXT` |
| 10 | `KB_EVT_DROPPED_TELEMETRY` (loss marker) |
| 11 | `KB_EVT_PTRACE` (keep in sync with `include/kb_scoring.h`) |

These values are a locked contract inside `kb-core`: do not renumber.

## 2. To clients: `KBEvent`

Defined in `kb-control-plane/proto/kb.proto`. The `event_type` string has **exactly two live values**, emitted by two `fanOutEvent` call sites in `controlplane.go`:

| `event_type` | Emitted by | `metadata` keys |
|---|---|---|
| `process_state` | `OnProcessState`, on every incoming `process_state` frame | `zone`, `composite`, `dim_syscall`, `dim_privilege`, `uid`, plus the learned-policy feature export (`feature_schema` and the [Feature Schema](Feature-Schema) keys) |
| `zone_transition` | `OnZoneTransition`, on every zone change | `from_zone`, `to_zone` |

Top-level `KBEvent` fields: `pid`, `ppid` (state only), `comm`, `event_type`, `score_delta`, `timestamp`, `metadata`.

**Nothing branches on `event_type` to compute or reweight a score.** The sensor sends a pre-computed score and `kbd` forwards it as `score_delta`. Scoring and zone classification are entirely the sensor's job ([Zone Model and Scoring](Zone-Model-And-Scoring)). Nothing routes on `syscall_nr`, `filename`, `dst_ip` or similar: those fields are not on this wire.

Subscribers filter with `EventFilter { event_types }`.

## 3. Alerts

`Alert` is a separate message on a separate stream:

| Field | Meaning |
|---|---|
| `alert_id`, `alert_type`, `pid`, `comm`, `confidence`, `severity`, `timestamp`, `evidence[]` | core fields |
| `protected_workload`, `owner_team`, `justification`, `policy_id` | CWP context when the target is a registered workload |

Alert types observed in `kbd`:

| `alert_type` | Raised when |
|---|---|
| `BORDERLANDS_ENTRY` | a process enters the BORDERLANDS zone |
| `EXFIL_BEACON_SUSPECTED` | the beacon detector flags a flow ([Exfiltration and Beacon Detection](Exfiltration-And-Beacon-Detection)) |

## Known consumer status

`docs/development/control-aads/kb-events-swarm-ingestion-gap.md` recorded that no `kb-aads` code originally consumed either event type. That gap has since been closed by the live pipeline (`kbd StreamEvents → IngestAgent → Patroller → …`; see [kb-aads](kb-aads)), but the doc itself has not been refreshed.

## Sensitive path list

Detection of credential-file reads is an *evidence flag* in the sensor, not an event type. The compiled-in floor and the operator-extendable list are in [Kernel Hook Points](Kernel-Hook-Points#sensitive-paths).

## Related

[Wire Protocol](Wire-Protocol) · [API Reference](API-Reference) · [Feature Schema](Feature-Schema)
