# Feature Schema (v7)

The single definition of the numeric features that learned policies see. One module, `kb-aads/features/schema.py`, is used by **training, offline evaluation and the live serving path**, so what a model is trained on is exactly what it receives at inference time. `kbd` emits the same keys in `KBEvent.metadata` with `feature_schema = "7"` (see [Event Contract](Event-Contract)).

Plan and rationale: `docs/development/control-aads/learned-policy-retraining.md`.

## Contract rules

1. **Every feature is something the sensor or `kbd` computes at inference time from process telemetry.** Nothing derived from an attack label, scenario id or target containment level may appear. `FORBIDDEN` (`event_type`, `scenario`, `scenario_id`, `category`, `label`, `target_containment`, `target_level`, `attack`, `is_attack`) is enforced by `build_vector`.
2. **Names, order, ranges and missing-value rules are fixed per `SCHEMA_VERSION`.** Changing any of them needs a new version. Checkpoints record the version they were trained on and are **refused** at serving time otherwise (`gate_checkpoint`).
3. Values are clipped to `[low, high]`. A missing key takes the listed default.

## The 25 features

| # | Feature | Range | Default | Since | Meaning |
|---|---|---|---|---|---|
| 1 | `score` | 0 to 100 | 0 | v1 | `kbd` EMA score |
| 2 | `zone` | 0 to 2 | 0 | v1 | SAFE / SUSPICIOUS / BORDERLANDS |
| 3 | `is_root` | 0 or 1 | 0 | v1 | observed euid == 0 |
| 4 | `score_delta` | −100 to 100 | 0 | v1 | score minus the previous sample for this pid |
| 5 to 10 | `dim_process`, `dim_syscall`, `dim_privilege`, `dim_file`, `dim_network`, `dim_memory` | 0 to 100 | 0 | v1 | the six sensor dimension scores |
| 11 | `telemetry_gap` | 0 or 1 | **1** | v1 | 1 = this window is known-incomplete **or unknown** (fails toward "unsure"); measured from `dropped_events` since v5 |
| 12 | `dest_class` | 0 to 5 | 0 | v2 | 0 none, 1 loopback, 2 private, 3 link-local, 4 multicast, 5 public |
| 13 | `dest_port` | 0 to 65535 | 0 | v2 | most recent NetFlow destination port for this pid |
| 14 | `dest_known` | 0 or 1 | 0 | v3 | last destination is inside `policy.yaml` `known_destinations` |
| 15 | `tree_dim_file` | 0 to 100 | 0 | v4 | max `dim_file` over the process **subtree** |
| 16 | `tree_dim_network` | 0 to 100 | 0 | v4 | max `dim_network` over the subtree |
| 17 | `tree_file_net` | 0 to 100 | 0 | v4 | lower of the two: high only when **both** kinds of evidence exist somewhere in the subtree |
| 18 | `sensitive_file_count` | 0 to 10 000 | 0 | v5 | sensitive-path opens (cumulative) |
| 19 | `cred_change_count` | 0 to 10 000 | 0 | v5 | credential changes via `commit_creds` (cumulative) |
| 20 | `dropped_events` | 0 to 10 000 | 0 | v5 | telemetry events dropped for this process (cumulative) |
| 21 | `seq_cred_then_connect` | 0 or 1 | 0 | v5 | credential/sensitive access, later an outbound connect (latched) |
| 22 | `seq_shell_then_connect` | 0 or 1 | 0 | v5 | shell exec, later an outbound connect (latched) |
| 23 | `seq_connect_then_memexec` | 0 or 1 | 0 | v5 | outbound connect, later RWX/anon-exec/cross-process write (latched) |
| 24 | `bytes_sent_kib` | 0 to 10 000 000 | 0 | v6 | KiB sent on IPv4/IPv6 sockets (cumulative) |
| 25 | `timing_entropy` | 0 to 3 | **3.0** | v7 | connect-interval entropy of the best-profiled flow; **low = regular timer loop** |

Order above is the order in `FEATURES` in `schema.py`; row "5 to 10" is the six dimensions.

## Version history

| Version | Added | Needed |
|---|---|---|
| v1 | score, zone, root flag, dimensions, telemetry gap | |
| v2 | `dest_class`, `dest_port` | server-side join of the existing NetFlow stream; **no wire change** |
| v3 | `dest_known` | operator `known_destinations` in `policy.yaml` |
| v4 | `tree_dim_file`, `tree_dim_network`, `tree_file_net` | parent pids already on the wire; `controlplane/tree.go`; walk bounded to 6 levels / 256 nodes |
| v5 | six counter/sequence features, measured `telemetry_gap` | new wire **msg 11** (`process_counters`) |
| v6 | `bytes_sent_kib` | new `security_socket_sendmsg` kprobe, opt-in `KB_BYTES_SENT=1` |
| v7 | `timing_entropy` | `internal/detection/exfil.go` interval entropy exported as a feature |

## "No data" versus "measured zero"

The schema is explicit about absent signals, because they are easy to misread:

- **v5 counters**: a sensor that never sends msg 11 leaves the keys *absent*, and they take the defaults, which means "no data".
- **`bytes_sent_kib`**: measured only when the sensor ran the hook (`KB_BYTES_SENT=1`); otherwise `kbd` omits the key and `0` means "no data, not sent nothing". Loopback TCP counts; local AF_UNIX does not. Only emitted alongside a `process_counters` message.
- **`timing_entropy`**: emitted only after **10** interval samples; before that the key is absent and `3.0` applies, which reads as "not beacon-like" and also means "no data".
- **`telemetry_gap`** defaults to **1** so that unknown fails toward caution.

## Known limits of the features

| Feature | Limit |
|---|---|
| `tree_*` | a long-lived parent whose descendants collectively read files and connect looks like "both" indefinitely; children re-parented to init leave the tree |
| `dest_class` | does not separate a legitimate backup upload from exfiltration at the same kind of address |
| `dest_known` | only as good as the operator's list; says nothing about *what* was sent |
| `timing_entropy` | the regularity signal only; `kbd`'s own Beacon alert additionally needs a CUSUM baseline |

## Changing the schema

1. Add the feature in the Go/C producer, then in `schema.py` with a **new `SCHEMA_VERSION`**.
2. Update `kbd`'s `feature_schema` value and the training-table builders (`scripts/attack-lab/export.py`, `build_training_table.py`).
3. Retrain: old checkpoints are rejected by `gate_checkpoint`, by design.
4. Record it in `CHANGELOG.md` and this page.

## Related

[Learned Policies](Learned-Policies) · [Wire Protocol](Wire-Protocol) · [Attack Lab](Attack-Lab) · [kb-aads](kb-aads)
