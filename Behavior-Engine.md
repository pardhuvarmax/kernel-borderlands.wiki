# Behavior Engine

The behaviour engine is the sensor-side brain of KB. It turns raw telemetry into **evidence flags**, matches **rules** over those flags and recent event order, and drives the per-process **state machine** that decides zones. It lives in `kb-core/userspace/behavior/` (`kb_evidence.c`, `kb_rules.c`, `kb_behavior.c`, `kb_scoring.c`).

```mermaid
flowchart LR
    E["eBPF events"] --> EV["Evidence accumulator: 64-bit mask + bounded history"]
    EV --> R["Rule engine: required/optional flags, sequences, time windows"]
    R --> SM["State machine: 7 ordered states"]
    SM --> Z["Zone mapper (3 zones)"]
    Z --> B["IPC bridge to kbd"]
    EV --> SC["Advisory scoring (6 dimensions, EMA)"]
    SC --> B
```

## Evidence flags

Each process has a 64-bit mask (`kb_evidence.h`). A flag is set when the sensor observes the behaviour. Flags are grouped by dimension.

| Group | Flag | Meaning |
|---|---|---|
| **Process** | `EXEC_FROM_TMP` | `execve` from `/tmp` or `/dev/shm` |
| | `EXEC_FROM_PROC` | `execve` from `/proc/*/fd` (memfd) |
| | `SPAWNED_SHELL` | a shell (`sh/bash/zsh/dash/fish`) started with **no controlling tty**, i.e. by a non-interactive process |
| | `ANOMALOUS_PARENT` | parent unusual for this command |
| | `RAPID_EXEC_BURST` | more than 10 execs in 5 s |
| | `EXECVEAT` | fd-based exec |
| **Privilege** | `PRIVILEGE_GAINED` | uid/euid dropped toward 0 |
| | `ROOT_ACHIEVED` | euid became 0 |
| | `CAP_GAINED` | capability set expanded |
| | `SETUID_ABUSE` | `setuid` after network activity |
| **Memory** | `RWX_MAPPING` | `mmap` with read+write+exec |
| | `ANON_EXEC` | anonymous executable mapping |
| | `WX_TRANSITION` | `mprotect` W → X |
| | `LARGE_ANON_EXEC` | anonymous exec mapping over 1 MB |
| | `PROC_MEM_WRITE` | write to `/proc/*/mem` |
| | `PROCESS_VM_WRITE` | `process_vm_writev` used |
| **File** | `SHADOW_ACCESS`, `PASSWD_ACCESS`, `SUDOERS_ACCESS`, `SSH_KEY_ACCESS` | tracked credential path opened |
| | `CRON_WRITE`, `BINARY_PATH_WRITE` | persistence-style writes |
| **Network** | `OUTBOUND_CONNECT` | any outbound connect |
| | `NONSTANDARD_PORT` | port outside 80/443/22/53 |
| | `C2_CANDIDATE_PORT` | port in the common C2 list (4444, 1337, …) |
| | `BIND_LISTENER` | bind + listen by a non-server process |
| | `DNS_TUNNEL_SUSPECT` | high-entropy DNS queries |
| | `RAPID_CONNECT_BURST` | more than 5 distinct IPs in 10 s |
| **Behaviour** | `HIGH_SYSCALL_ENTROPY` | KL divergence over threshold |
| | `PTRACE_USED` | `ptrace` attach/seize/poke/setregs on another process |
| | `SECCOMP_BYPASS_ATTEMPT`, `UNUSUAL_SYSCALL_SEQ` | defined; see source for current wiring |

**Wiring status.** All behaviour-rule evidence flags are set by the sensor as of the unreleased changes after 1.1.0: five of the six previously dormant flags (`EXEC_FROM_TMP`, `EXEC_FROM_PROC` and `SPAWNED_SHELL` from the exec pathname, `ANON_EXEC` from an anonymous `PROT_EXEC` mmap, `RAPID_CONNECT_BURST` from more than 5 distinct destination IPs in 10 s) and then the sixth, `PTRACE_USED`, via the new `sys_enter_ptrace` hook. Known limits: the exec path is the `execve` argument (relative paths are not resolved) and `mprotect` cannot tell anonymous from file-backed memory. This **changed live detection**: rules that could never fire now can (for example a non-interactive shell that connects out may reach SUSPICIOUS), so alert noise on busy hosts can rise. Corpora captured before this change predate it.

## The 19 rules

Rules are defined in `kb-control-plane/config/rules.yaml`, compiled by `kbd`, and pushed to the sensor at connect time (`msg_type 3`; see [Wire Protocol](Wire-Protocol)). Each rule has required flags, optional flags (with a minimum count), an optional ordered `sequence`, a `window_seconds`, a `min_source_state`, a `target_state` and a `reason`.

| # | Rule | From | To | Matches |
|---|---|---|---|---|
| 1 | `known_ioc_sequence` | SAFE (direct) | **COMPROMISED** | exec → outbound connect → RWX within 30 s |
| 2 | `reverse_shell_compromised` | BORDERLANDS | **COMPROMISED** | outbound connect → shell exec |
| 3 | `injection_ptrace_compromised` | BORDERLANDS | **COMPROMISED** | RWX mapping → ptrace |
| 4 | `injection_proc_mem_compromised` | BORDERLANDS | **COMPROMISED** | RWX mapping → `/proc/*/mem` write |
| 5 | `escalation_exfil_compromised` | BORDERLANDS | **COMPROMISED** | privilege escalation → credential file access → outbound connect within 120 s |
| 6 | `rwx_memory_abuse` | SUSPICIOUS | **BORDERLANDS** | RWX mapping by an *already suspicious* process (a clean JIT or browser mapping RWX is not enough) |
| 7 | `ptrace_injection_borderlands` | SUSPICIOUS | **BORDERLANDS** | ptrace from a suspicious process |
| 8 | `c2_port_connection` | SUSPICIOUS | **BORDERLANDS** | connection to a common C2 port |
| 9 | `proc_mem_write_borderlands` | any (direct) | **BORDERLANDS** | cross-process memory write (`process_vm_writev` or `/proc/*/mem`) |
| 10 | `rapid_connect_burst_borderlands` | SUSPICIOUS | **BORDERLANDS** | many distinct destinations in a short window |
| 11 | `multi_anomaly_suspicious` | OBSERVED | **SUSPICIOUS** | 3 or more distinct anomaly indicators |
| 12 | `privilege_plus_network_suspicious` | OBSERVED | **SUSPICIOUS** | privilege change + outbound connect |
| 13 | `cred_file_access_suspicious` | OBSERVED | **SUSPICIOUS** | shadow, passwd, sudoers or SSH key touched |
| 14 | `anon_exec_mapping_suspicious` | OBSERVED | **SUSPICIOUS** | anonymous executable mapping |
| 15 | `shell_spawn_suspicious` | OBSERVED | **SUSPICIOUS** | non-interactive shell spawn |
| 16 | `unexpected_outbound_connection` | SAFE | **OBSERVED** | any outbound TCP/UDP connect |
| 17 | `privilege_change_observed` | SAFE | **OBSERVED** | uid/euid drop or capability expansion |
| 18 | `high_syscall_entropy_observed` | SAFE | **OBSERVED** | syscall profile deviates (KL divergence) |
| 19 | `first_anomaly_observed` | SAFE | **OBSERVED** | first anomaly of any kind |

> Rows 4, 5, 10, 14, 15 and 19 were added after the original behaviour-engine report; `docs/development/core-control/behavior-engine.md` still lists the original 13. The table above was checked against the 19 compiled-in rules in `kb-core/userspace/behavior/kb_rules.c` (states, windows and descriptions). The operator-editable copy is `rules.yaml`, which `kbd` pushes at connect time and which overrides these defaults.

### Why `rwx_memory_abuse` needs SUSPICIOUS first

JITs, browsers and some runtimes legitimately map RWX. A plain RWX mapping from a clean process is therefore *not* promoted; combined with prior suspicion it is. This is a deliberate false-positive control.

### Direct promotions

A rule whose `min_source_state + 1 < target_state` skips the one-level-at-a-time clamp. Shipped direct promotions: `known_ioc_sequence` (SAFE → COMPROMISED) and `proc_mem_write_borderlands` (SAFE → BORDERLANDS). Cross-process memory injection is judged serious enough to skip the ladder.

### Reasons

Every transition carries a `KB_REASON_*` code, surfaced in alerts, logs and audit entries (for example `KB_REASON_REVERSE_SHELL_CHAIN`, `KB_REASON_C2_PORT_CONNECT`).

## Editing rules safely

- Rules are **compiled, not hand-edited on the sensor side**: change `rules.yaml`, then restart/reconnect the sensor (rules go out on connect via `pushConnectTimeFrames`). Send order is load-bearing: **rules first, then sensitive paths**.
- `kbd --rules` selects the file (default `config/rules.yaml`); an empty value disables the push and the sensor falls back to compiled-in defaults.
- Every rule change needs a unit test in `kb-core/tests/test_behavior.c` (sequential transitions, direct IOC, window expiry).
- Packed rule struct on the wire: `kb_wire_attack_rule`, **220 bytes**; keep C and Go byte-identical.

## Tests

```bash
cd kb-core && make && ./tests/test_behavior       # state machine and rule behaviour
./tests/test_all_hooks.sh                         # live hook triggers (never pass sudo passwords to it)
```

## Related

[Zone Model and Scoring](Zone-Model-And-Scoring) · [Kernel Hook Points](Kernel-Hook-Points) · [Wire Protocol](Wire-Protocol) · [Feature Schema](Feature-Schema) · `docs/development/core-control/behavior-engine.md`, `dynamic-rules.md`
