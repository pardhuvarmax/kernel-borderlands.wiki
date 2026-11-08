# Release History

A condensed history. The authoritative record, with measurements and file lists, is `CHANGELOG.md`.

## Releases

| Version | Date | Summary |
|---|---|---|
| **v0.1.0** | 2026-10-27 | Pre-release: first `.deb` and Arch packages, both field manuals, real systemd units, `kbctl up/down/status`, SSH operator console, dashboard served by `kbopd`. First real-host test on an Ubuntu 24.04 VM found three bugs (sshd capability set, locked `operator` account, `kba.sock` group) |
| **v1.0.0** | 2026-10-28 | First release. **TERMINATE really kills**, behind CPM and CWP in both `kbd` and the sensor; acknowledged-kill protocol |
| **1.1.0** | 2026-10-29 | Hardening: live agent pipeline, real swarm enforcement, flood limits, learned policies gated off, Go TLS uprobe fix. In packaging; **not yet a GitHub release** |
| **Unreleased** | since 2026-11-01 | See below |

### Unreleased since 1.1.0 (highlights)

- **Evidence**: all behaviour-rule evidence flags now set by the sensor (including `PTRACE_USED` via a new hook); process-tree evidence; destination identity (`known_destinations`); per-process counters (wire msg 11) and `bytes_sent_kib` (opt-in). Feature schema v2 → **v7**.
- **Robustness**: perf-buffer fallback transport; BPF-LSM support probe (telemetry-only when absent).
- **Control plane**: acks and containment travel on the control socket; flood-safe paths; `timing_entropy` exported.
- **Lab**: 17 attack-lab corpora, real-byte and destination-mix scenarios, `batch.py` unattended windows with guaranteed restore, pooled baselines, LID-DS image builds (13 of 15).
- **Site and CI**: rebuilt project site with team section; Actions bumped to Node 24 releases; graphify output removed.

## Milestones

| When | Milestone |
|---|---|
| 2026-05-02 | repository created |
| 2026-06 | AADS technical requirements; first eBPF tracepoints; CO-RE and cross-kernel portability specs; Tejaswini and Karthik onboarded; control-plane proto and daemon init |
| 2026-07-03 to 07-06 | scoring engine and UDS bridge; SQLite checks; BPF LSM, behaviour state machine, TLS uprobes |
| 2026-07-08/09 | `kb-checker`: Rust daemon, SHA-256 bytecode audits, self-healing maps, single-instance lock, systemd recovery, hard fallback containment |
| 2026-07-11 | dashboard (Vite/React) created; containment restore and LSM coverage; Go IPC listener and enforcer |
| 2026-07-13/14 | CPM, CWP and gap fixes; token-bucket rate limiting; telemetry batching |
| 2026-07-15 to 07-17 | process-exit lifecycle; AADS gRPC-over-UDS client and JJE consensus; `kb-tui` rebuilt as a real ratatui console; configurable sensitive paths |
| 2026-08 | Ray integration; containment RL report; repository analysis |
| 2026-09 | out-of-band exfiltration/beacon detector (2026-09-07); signed CWP workload policy; further CWP/CPM and control-plane hardening (see `CHANGELOG.md` for the dated list) |
| 2026-10-27 to 10-29 | packaging, real-host tests, 0.1.0 → 1.0.0 → 1.1.0 |
| 2026-10-31 → | learned-policy feature contract, attack lab, label-leak finding |

## Lessons: the sudo/PAM lockout (2026-07-17)

While verifying a fix, the LSM sensitive-path block fired correctly for the first time, and immediately blocked reads of `/etc/sudoers` and `/etc/shadow` **system-wide**, because it was applied to every process rather than only contained ones. `sudo` reads `/etc/sudoers` on every call and PAM's `pam_unix` reads `/etc/shadow`, so even `pkexec` failed; recovery needed another privileged path.

**Fix:** the block is now containment-scoped. **Takeaway:** test LSM blocking by containing a *disposable* process first, never by checking the floor list against the real files on a machine you still need.

## Other lessons worth remembering

| Date | Lesson |
|---|---|
| 2026-10-27 | `Requires=` between `kb-checker` and `kb-sensor` made the checker kill itself during its own recovery; use `Wants=` |
| 2026-10-27 | the operator sshd config must not live in `sshd_config.d/`: the host sshd binds 2222 too |
| 2026-10-31 | a sensor Go-uprobe bug (virtual address used as file offset) crash-looped `tailscaled` and froze a VM; fixed in `1efe00a`, opt-out `KB_TLS_GO_UPROBE=0` |
| 2026-10-31 | the legacy RL checkpoints read a scenario code derived from the label; **train–serving skew**, so legacy accuracy numbers are not live evidence |
| 2026-11 | turning on previously dormant evidence flags **changes live detection**; older corpora predate it |
| 2026-11 | docs drift silently (the event contract, the wire doc footer): verify against code and fix the doc in the same change |

## Contributors

- **Pardhu Varma**: `kb-core` (LSM, tracing, skeletons), `kb-checker`, specs, boot sequence, release/lab engineering.
- **Rupa Karedla**: React/TypeScript SOC dashboard, HTTP/SSE integration, userspace documentation.
- **Tejaswini**: Go control plane, CGO bindings, SQLite storage, gRPC, event normalisation.
- **Karthik**: AADS research, Ray/IPC, swarm, attack lab and dataset tooling.

## Related

[Evaluation Results](Evaluation-Results) · [Research and Roadmap](Research-And-Roadmap) · [Team](Team)
