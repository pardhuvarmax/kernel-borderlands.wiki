# FAQ

### What is Kernel Borderlands in one sentence?
A Linux runtime defence that scores process *behaviour over time* with an eBPF sensor, enforces graded containment through BPF-LSM behind authorisation gates, optionally takes advice from an agent swarm, and audits everything in a tamper-evident chain. See [Home](Home), [Architecture](Architecture).

### Why not SELinux/AppArmor, or a signature IDS?
Signatures are reactive; static LSM policy cannot adapt when a legitimate binary is hijacked; userland monitors can be silenced by a privileged attacker. KB watches behavioural *transitions* from Ring 0. It is complementary, not a replacement: SELinux/AppArmor still run alongside (KB adds `bpf` to the LSM list).

### Is it production ready?
No. It is a research prototype, evaluated only on a lab VM with scripted loopback scenarios, with `kb-checker` currently down. See [Evaluation Results](Evaluation-Results) and [Security Model](Security-Model).

### Does KB need the AI layer?
No. AADS is optional and advisory. Enforcement is deterministic in `kbd` and the sensor, and no agent recommendation is enforced on its own. See [kb-aads](kb-aads).

### Which kernel do I need?
BTF is mandatory. The architecture docs set 5.8 as the minimum (ring buffer); the project site says 5.10+; plan for 5.15+. Older kernels need the perf-buffer build. BPF-LSM is needed for *enforcement*; without it the sensor is telemetry-only. See [Cross-Kernel Portability](Cross-Kernel-Portability).

### Is a process killed when its score hits 75?
No. Zones come from the rule-driven state machine, the score is advisory. BORDERLANDS applies an automatic **CGROUP throttle**, and a **kill happens only if `auto_terminate: true`** is set for that process name (default off), and only after the sensor acknowledges. See [Zone Model and Scoring](Zone-Model-And-Scoring), [Containment Model](Containment-Model).

### How is a recycled PID handled?
Frames carry `start_time_ns`; `kbd` checks it before acting and skips and logs on mismatch. TERMINATE uses a pinned pidfd. See [Zone Model and Scoring](Zone-Model-And-Scoring#pid-reuse).

### Can KB kill `systemd`, itself, or my database?
Not by design. CPM refuses PID 1, kernel threads, protected PIDs/executables and KB's own components; CWP protects registered workloads. Register your own critical services in `workloads.yaml`. See [CPM and CWP](CPM-And-CWP).

### Why is `kb-checker` down?
Its fail-closed protocol can kill the sensor and firewall the host over a missing dependency, so it is held down while repaired. See [kb-checker](kb-checker).

### Where is state stored?
`/var/lib/kbd/state.db` (SQLite WAL) behind an in-memory L1 cache; the audit log lives there too. See [Storage and Audit](Storage-And-Audit).

### Is the audit log tamper-proof?
Tamper-*evident*: each entry hashes the previous one and `kbctl audit verify` finds the first break. A root attacker who rewrites everything consistently needs an external anchor to be caught.

### Does KB see my encrypted traffic?
Only through out-of-band uprobes on common TLS libraries (OpenSSL, GnuTLS, NSS, Go) inside the sensor; plaintext is not sent to `kbd`. Treat the sensor and its logs as sensitive. See [Kernel Hook Points](Kernel-Hook-Points).

### What does it cost in performance?
Measured on one machine: +38 ns per null syscall, +0.4% on a parallel compile, about 40 MB resident. A re-run on the current build is pending. See [Evaluation Results](Evaluation-Results).

### How good is detection?
In lab runs, rules at BORDERLANDS flagged 18/178 attacks and **0/194** benign executions; at SUSPICIOUS 140/178 attacks but 90/194 benign. Scripted C2 beacons are not detected. See [Evaluation Results](Evaluation-Results).

### Why are the learned (RL) policies off?
The shipped checkpoints learned a label-derived field that does not exist at serving time. They are gated off until retrained on sensor-derived features. See [Learned Policies](Learned-Policies).

### The dashboard buttons do nothing.
The mutating routes need `KB_HTTP_API_TOKEN`; open via `kbctl dashboard open`. See [Troubleshooting](Troubleshooting).

### Can I run just one part?
Mostly yes: sensor + `kbd` give full deterministic detection and enforcement; AADS, dashboard, TUI and MCP are optional surfaces.

### What changes between the wire and the schema versions?
The wire is at **v3** (new message types are additive). The learned-policy feature schema is at **v7**. They are independent. See [Wire Protocol](Wire-Protocol), [Feature Schema](Feature-Schema).

### What licence is it?
GPL-3.0 (`LICENSE`). Earlier wiki text saying AGPLv3 was wrong.

### Where do I report a bug versus a vulnerability?
Bugs: GitHub issues. Vulnerabilities: privately by email, see [Security Model](Security-Model#reporting-vulnerabilities). Conduct concerns: `teamkbdevelopers@gmail.com`.

### How do I cite it?
See [Research and Roadmap](Research-And-Roadmap#paper-and-citation).
