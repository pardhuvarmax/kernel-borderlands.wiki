# FAQ

### What is Kernel Borderlands, in one sentence?

A kernel-level (Ring 0) Linux runtime defense framework that classifies process behavior — not individual events — using eBPF telemetry, a weighted behavioral scoring engine, and an optional multi-agent AI layer for adaptive response. See [[Home]] and [[Architecture]].

### Why not just use SELinux/AppArmor, or a signature-based AV/IDS?

Signature tools are reactive and miss novel/obfuscated attacks. Policy-based LSMs enforce static rules that can't adapt when a legitimate binary is hijacked, or when an attacker stays entirely within permitted syscalls. Userland monitors (audit daemons, SIEM agents) can be silenced by a sufficiently privileged attacker without touching kernel state. KB's design insight is evaluating **behavioral transitions over time** across six weighted dimensions, from Ring 0, which none of the above do. See [[Architecture]].

### Does KB require the AADS (AI) layer to function?

No. AADS (Layer 3) is optional and strictly advisory. Enforcement (Layer 2, the `kbd` Control Plane) runs independently and is the only layer with actual enforcement authority — no action is ever taken solely on an agent's recommendation. See [[kb-aads]] and [[Architecture]].

### What kernel version do I need?

5.8+ with BTF support, minimum. 5.15+ is recommended. See [[Cross Kernel Portability]] for the full compatibility matrix and why KB checks *capabilities* rather than trusting the reported kernel version alone.

### How does KB avoid enforcing on a reused PID?

Every `ZoneTransition` message carries `start_time_ns`. Before applying containment or `SIGKILL`, the Control Plane calls `VerifyStartTime(pid, start_time_ns)` against its L1 cache — a mismatch means the PID was recycled since the transition was computed, and enforcement is skipped (and logged) rather than applied blindly. See [[Wire Protocol]] and [[Zone Model And Scoring]].

### What happens if the wire protocol between kb-core and kb-control-plane drifts?

It's happened before — see the history note in [[Wire Protocol]] (the `ProcessState` struct was miscounted at 130 bytes when the verified size is 128). The mitigation going forward: derive expected frame size from `sizeof()` on the C struct, never hand-count from a doc, and assert on `length` vs. expected size per `msg_type`+`version`, logging loudly on mismatch. See [[Contributing]] for the process.

### Where's the durable state stored?

A two-tier store: an in-memory L1 (`sync.Map`, ~30–50ns access, authoritative for enforcement) backed by an async L2 SQLite WAL database (durable, auditable, never on the enforcement hot path). Full rationale in `docs/shared-docs/ADR/ADR-1.md`, summarized in [[kb-control-plane]].

### Is the audit log tamper-evident?

Yes — SHA-256 hash-chained, append-only (`audit_log` table), each entry hashes the previous entry's hash. `VerifyChain()` walks the chain and reports the first broken link. See [[kb-control-plane]].

### What's the difference between "windowed" and "lifetime" syscall entropy?

Windowed entropy (EMA-smoothed deltas since the last scan) drives the actual composite/EMA score and zone classification — "is this process behaving unusually *right now*." Lifetime entropy (from raw cumulative counts) is advisory-only history — "was this process *ever* unusual" — and never affects enforcement. See [[Zone Model And Scoring]].

### Can I run just one subsystem without the others?

Mostly yes, by design (four strict layers, minimal cross-layer coupling): `kb-core` + `kb-control-plane` alone gives you full deterministic detection/enforcement. AADS, the dashboard, and the TUI are independently optional observation/reasoning surfaces. See [[Architecture]].

### Where do I report a security concern vs. a code of conduct concern?

Code of conduct: `teamkbdevelopers@gmail.com` (see `CODE_OF_CONDUCT.md`). For security-sensitive findings in the framework itself, follow the repository's standard issue process described in [[Contributing]] unless the maintainers specify a private disclosure channel.

See also: [[Home]], [[Architecture]], [[Contributing]].