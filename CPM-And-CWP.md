# CPM and CWP: the authorisation gates

Two independent gates decide whether a containment request may touch a given process. Both run in the **sensor** (`kbd_sensor.c`, `handle_incoming_containment_cmd()`), immediately before the write to `contained_pids_map`. `kbd` also applies its own copy before it sends a command, so a refusal is visible early in the audit log.

| | **CPM** Critical Process Module | **CWP** Critical Workload Protection |
|---|---|---|
| Protects | The OS and KB itself | *Your* mission-critical applications |
| Configured by | Built in (structural), plus admin-designated infrastructure | `workloads.yaml` (opt-in, empty by default) |
| Can policy override it? | **No** | Yes, it *is* policy |
| Order | **First** | Second |
| Docs | `docs/features/CPM.md`, `cpm-implementation.md` | `docs/features/CWP.md` |

Neither gate does detection or scoring. CPM and CWP are strictly **authorisation**; protected processes are still fully monitored and scored.

## CPM: what it refuses

- **PID 1** (a kernel panic or total loss of service management otherwise)
- **Kernel threads**, detected structurally
- **KB's own components** (the sensor containing itself would blind the platform, and malware that could trigger containment of the sensor would turn KB's engine against itself)
- **Protected PIDs** (`protected_pids_map`) and **protected executables** (`protected_exec_paths_map`), registered at start-up and on `exec()`

Design goal: make these failures *structurally impossible*, not merely unlikely. Whatever the detection engine believes, or how confident or urgent the request, CPM is a mandatory independent checkpoint.

**Implementation note.** The spec describes `cpm_classify()` as in-kernel. In this codebase containment is decided in Go and applied by `handle_incoming_containment_cmd()` in userspace C, so the classifier lives there. The BPF-side building blocks (maps, kernel-thread detection, `exec()` registration) are in eBPF as specified.

**Open follow-up.** The receiver for operator-pushed protected executables exists (wire msg type 7), but `kbd` has **no sender** for it yet. Today CPM's protected set comes from start-up self-registration and reconciliation.

## CWP: how to protect your own workloads

1. Add entries to `kb-control-plane/config/workloads.yaml` (installed to `/etc/kb/`):

```yaml
critical_workloads:
  - path: /usr/bin/postgres
    identity_tier: path
    owner_team: data-platform
    justification: "Primary production OLTP database"

  - path: /usr/bin/vault
    identity_tier: hash            # also requires the binary's SHA-256 to match
    # expected_hash: <sha256>      # omitted: kbd computes it from the file on load
```

2. Push it live without restarting `kbd`:

```bash
kbctl workload reload
```

| Setting | Behaviour |
|---|---|
| `identity_tier: path` (default) | Matches on the resolved executable path |
| `identity_tier: hash` | Also requires the binary's SHA-256. After **every legitimate binary upgrade**, re-run `kbctl workload reload` or the entry rejects the new (correct) binary. |
| Signing (optional) | Start `kbd` with `--workloads-pubkey <path>` and the file **must** carry a valid `policy_metadata` block (`version`, `signed_by`, `signature`) or it is rejected outright. Create keys and sign with `kbctl workload keygen` and `kbctl workload sign <workloads.yaml>`. Unsigned stays valid while `--workloads-pubkey` is unset. |
| `owner_team`, `justification` | Parsed and logged for documentation; not sent to the sensor |

On the wire (msg type 8, `kbd` → sensor): per entry a 64-byte zero-padded path, a 1-byte identity tier and a 32-byte expected SHA-256, **97 bytes per entry**. `kbd` pushes it at connect time and on reload. See [Wire Protocol](Wire-Protocol).

## Decision table

| CPM | CWP | Outcome |
|---|---|---|
| Reject | not evaluated | Refused; CPM reason (codes 1 to 4) |
| Allow | Reject | Refused; CWP reason (codes 5 or 6), elevated alert |
| Allow | Allow | Proceeds to `contained_pids_map`, then LSM enforcement |

The sensor replies to **every** command with a `containment_ack`, so `kbd` knows whether a request was applied or refused ([Containment Model](Containment-Model)).

## Why CWP is evaluated second

CPM answers "would this destabilise the OS or the sensor?", an answer that must never depend on configuration. CWP answers "did the organisation decide this application must not be auto-contained?", a business decision layered on a stable base. Evaluating CPM first guarantees that a mistaken CWP entry can never defeat CPM's protections.

## Hardening notes

- The SHA-256 identity check (the *hash* tier) defends against a malicious binary placed at a protected path; path-only protection trusts the filesystem. `kbd` also enforces its own copy of the CWP registry in the Go-side TERMINATE gate (`internal/enforcement/guard.go`).
- Orphaned workload entries are swept periodically by the sensor.
- The sensitive-path map is frozen after the start-up merge (`bpf_map_freeze`), after the one-shot read from the bridge.

## Related

[Containment Model](Containment-Model) · [Configuration Reference](Configuration-Reference) · [kbctl Reference](kbctl-Reference) · [Security Model](Security-Model)
