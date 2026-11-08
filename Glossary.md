# Glossary

| Term | Meaning |
|---|---|
| **AADS** | Autonomous Agentic Defense System: the optional, advisory Python/Ray swarm (`kb-aads`) |
| **Advisory score** | the 0 to 100 Behavioral Risk Score; informational, never triggers a zone change |
| **Ack (containment ack)** | the sensor's reply (wire msg 10) saying whether a containment command was applied or refused |
| **Allowlist** | verified system binaries exempt from *automatic* containment (`allowlist.yaml`) |
| **BORDERLANDS** | the most severe zone; entering it raises `BORDERLANDS_ENTRY` and applies the automatic CGROUP throttle |
| **BPF-LSM** | eBPF programs attached to Linux Security Module hooks; KB's enforcement mechanism (needs `bpf` in the LSM list) |
| **BTF** | BPF Type Format: kernel type information at `/sys/kernel/btf/vmlinux`, required for CO-RE |
| **Beacon** | a regular, timer-driven outbound check-in typical of C2 |
| **CGROUP** | containment level 1: cgroup v2 resource throttle |
| **CO-RE** | Compile Once, Run Everywhere: BTF-relocated eBPF that loads on many kernels |
| **Composite / EMA score** | weighted sum of six dimensions, exponentially smoothed with α = 0.3 |
| **Containment level** | 0 NONE, 1 CGROUP, 2 SECCOMP, 3 NAMESPACE, 4 TERMINATE |
| **`contained_pids_map`** | kernel map of PID → level; written only by the sensor |
| **CPM** | Critical Process Module: structural gate protecting PID 1, kernel threads and KB itself |
| **CUSUM** | cumulative-sum drift test used on connection frequency |
| **CWP** | Critical Workload Protection: operator-registered applications excluded from automatic containment |
| **Dimension** | one of six scored behaviour areas: process, syscall, privilege, file, network, memory |
| **Evidence flag** | a bit in a process's 64-bit mask, for example `KB_EV_RWX_MAPPING` |
| **Executor** | AADS agent that carries a verdict to `kbd` as staged decisions |
| **`kba.sock` / `kbc.sock` / `kbct.sock` / `kbd.sock`** | gRPC API / checker diagnostics / control push / telemetry sockets under `/run/kb/` |
| **`kbd`** | the Go control-plane daemon (`kb-control-plane`) |
| **`kbd_sensor`** | the C userspace sensor that loads the BPF object and runs the behaviour engine |
| **`kbopd`** | service serving the embedded dashboard on `127.0.0.1:8082` |
| **JJE** | Judge / Jury / Executor consensus pipeline |
| **L1 / L2** | in-memory `sync.Map` cache / SQLite WAL store |
| **LID-DS** | Leipzig intrusion-detection dataset (2021) with real vulnerable services; used for real-exploit captures |
| **NAMESPACE** | containment level 3: also denies every file open and new executable memory |
| **Observe-only** | `KB_OBSERVE_ONLY=1`: automatic actions logged as `OBSERVE_ONLY_WOULD_*` instead of applied |
| **OBSERVED** | behaviour state between SAFE and SUSPICIOUS (still zone SAFE) |
| **PID-reuse guard** | `start_time_ns` check preventing action on a recycled PID |
| **PPO** | Proximal Policy Optimisation, the RL algorithm for the Jury/Containment policies |
| **Rule** | one of 19 behaviour patterns over flags, sequence and a time window |
| **Schema (feature schema)** | the versioned feature contract for learned policies (currently v7) |
| **SECCOMP** | containment level 2: denies exec, network connect/bind and sensitive files (enforced by LSM hooks) |
| **State machine** | SAFE, OBSERVED, SUSPICIOUS, BORDERLANDS, COMPROMISED, CONTAINED, RECOVERING |
| **Swarm** | the Patroller / Hunter / Healer / Containment / Signal-relay agents plus JJE |
| **SUSPICIOUS** | middle zone; rules matched something worth attention |
| **`telemetry_gap`** | feature set when events were dropped or the window is unknown |
| **TERMINATE** | containment level 4: SIGKILL via a pinned pidfd, only after an `applied` ack |
| **Tier 1/2/3 events** | sensor priority classes: never-dropped, compressible, filtered at source |
| **Zone** | SAFE (0), SUSPICIOUS (1), BORDERLANDS (2): the coarse classification used on the wire and in UIs |

See also [Architecture](Architecture) and [FAQ](FAQ).
