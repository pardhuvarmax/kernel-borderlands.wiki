# Security Model

What KB defends, what it trusts, how it protects itself, and where it is weak. Honest limits matter more than claims: this is a **research prototype**.

## Threat model

| In scope | Examples |
|---|---|
| Post-exploitation behaviour on a Linux server | credential theft, privilege escalation, process injection, reverse shells, in-memory payloads, C2 beaconing, staged exfiltration |
| Compromise of a single process or tenant workload | contain it without taking the host down |
| Misbehaving automation | an agent or script recommending something destructive |

| Out of scope / not claimed | Why |
|---|---|
| Initial exploitation prevention | KB reacts to behaviour; it is not a patching or WAF layer |
| Kernel rootkits and attackers who already control Ring 0 | they sit beneath the sensor. Mitigation (integrity attestation, an out-of-band hardware appliance) is future work and separate ([Research and Roadmap](Research-And-Roadmap)) |
| Production-grade assurance | no external audit, small evaluation set |
| Non-x86_64, non-Linux | unsupported |

## Trust boundaries

```
 untrusted: workloads, network
        │
 ┌──────▼──────────── Ring 0 ──────────────┐
 │ eBPF programs (verifier-checked)        │  trust anchor for observation + LSM enforcement
 └──────┬──────────────────────────────────┘
        │ UDS 0660 root (kbd.sock / kbct.sock)
 ┌──────▼─────── kbd (root, hardened unit) ─┐   authoritative for policy, audit
 └──────┬──────────────────────────────────┘
        │ UDS root:kb 0660 (kba.sock)          advisory clients: AADS, kbctl, TUI, MCP
        │ loopback HTTP + bearer token         dashboard
        │ SSH :2222 (keys only, ForceCommand)  remote operators
```

## Principles and how they are enforced

| Principle | Mechanism |
|---|---|
| **Enforcement is deterministic** | AADS output is advisory; `kbd` applies identity allowlist, per-agent rate limit, its own CPM/CWP gates and a 0.85 confidence floor for TERMINATE; the sensor gates again; a kill needs an ack |
| **Least privilege** | no SSH server in `kbd`; separate `sshd@kb-operator` with `ForceCommand`; unprivileged `operator` account; `kba.sock` group-limited |
| **Minimal network surface** | UDS everywhere; HTTP on `127.0.0.1`; the only network service is the operator sshd |
| **Fail safe** | unknown PID fails open for containment (documented); no-token HTTP routes are *disabled*, not open; missing BPF-LSM yields telemetry-only; a missing ack means no kill |
| **Protect the protector** | CPM refuses to contain PID 1, kernel threads and KB itself; the sensor's own non-syscall activity is reported as `[SENSOR][CRITICAL]` |
| **Tamper evidence** | SHA-256 chained audit log, `kbctl audit verify` ([Storage and Audit](Storage-And-Audit)) |
| **Defense in depth on identity** | CWP hash tier defeats a binary swapped at a protected path; allowlist requires verified system paths and root-owned, non-writable files; a process cannot exempt itself by renaming its `comm` |
| **Safe test practice** | contained-only LSM blocks, observe-only mode, isolated lab VMs |

Systemd hardening on `kbd`: `NoNewPrivileges`, `PrivateTmp`, `ProtectHome`, `MemoryDenyWriteExecute`. `kbopd` and `kbagents` add `ProtectSystem=strict`, `ReadWritePaths=/run/kb`, empty `CapabilityBoundingSet`. `kbd` and the checker deliberately skip capability dropping because the checker's last-resort protocol needs root, `CAP_KILL`, `CAP_NET_ADMIN` and bpffs rights, and an enumeration mistake would fail exactly when it matters.

Compiler hardening for the sensor: stack protector, stack-clash protection, PIE, RELRO, `-z now`.

## Known weaknesses (read before relying on KB)

1. **`kb-checker` is down.** No bytecode/map integrity audit, no liveness watchdog and no boot gate in 1.1.
2. **Agent identity is a string, not a credential.** `authorized_by`/`agent_id` are allowlisted names; anyone who can reach `kba.sock` (group `kb`) can claim them. Cryptographic identity (and an SSH CA) is planned.
3. **Audit is tamper-evident, not tamper-proof.** A root attacker who rewrites the whole chain consistently is not caught without an external anchor.
4. **Root attackers.** A fully privileged attacker can stop services, unload programs or edit configs. KB raises the cost and leaves evidence; it does not stop a determined root user without the hardware/attestation work.
5. **Detection gaps.** C2 beaconing is not reliably detected; SUSPICIOUS is noisy on admin-heavy hosts ([Evaluation Results](Evaluation-Results)).
6. **Policy is powerful.** `auto_terminate: true` can kill production processes. It is opt-in per process name and off by default.
7. **Containment-scoped blocking** means a never-contained process can still *read* secrets; reads are flagged and scored, and containment follows. Detection latency (median 3 ms in the lab) is the window.
8. **Config trust.** `policy.yaml`/`rules.yaml` are root-owned inputs; CWP registries can be signed, the others cannot yet.

## Data handled

KB observes process metadata, syscall classes, file *paths* (not contents), network 5-tuples (no payloads on the wire to `kbd`) and, for TLS uprobes, plaintext inside the sensor. Treat the sensor and its logs as sensitive; do not ship raw captures that include real credentials or hostnames. Attack-lab corpora are scripted loopback data.

## Reporting vulnerabilities

**Do not open public issues for vulnerabilities.** Email the maintainers (addresses in `SECURITY.md`) with subject `SECURITY VULNERABILITY: <summary>` including description and impact, affected subsystem, proof of concept, and environment (kernel, distro, eBPF configuration). Acknowledgement is targeted within 12 to 24 hours (48 at most). Only the latest release is supported (`SECURITY.md` currently lists v1.0.x; the current packaged line is 1.1.0).

## Safe-use rules

- Run only on hosts you are prepared to restrict; snapshot VMs.
- Never test blocking against real `/etc/sudoers` or `/etc/shadow` on a host you need.
- Keep attack-lab work on isolated, host-only networks.
- Do not enable observe-only or replace binaries on shared VMs without the owner's go-ahead.

## Related

[Containment Model](Containment-Model) · [CPM and CWP](CPM-And-CWP) · [Storage and Audit](Storage-And-Audit) · [kb-checker](kb-checker)
