# Kernel Borderlands (KB)

**Behavioral defense at Ring Zero.** Kernel Borderlands is a kernel-level runtime defense framework for Linux. An eBPF sensor scores what processes *do over time*, BPF-LSM hooks enforce graded containment behind authorisation gates, an optional Ray agent swarm advises, and every decision lands in a tamper-evident audit chain.

![Linux](https://img.shields.io/badge/Linux-5.8+-black?logo=linux)
![eBPF](https://img.shields.io/badge/eBPF-CO--RE-blue)
![Go](https://img.shields.io/badge/Go-control%20plane-00ADD8?logo=go)
![Rust](https://img.shields.io/badge/Rust-checker%20%7C%20TUI-orange?logo=rust)
![Python](https://img.shields.io/badge/Python-AADS-3776AB?logo=python)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)
![Status](https://img.shields.io/badge/Status-Active%20development-success)

> **Status (wiki synced to repository commit `a99fcb6`, 2026-11-08).** Open-source research prototype, release **1.1.0** packaged, further changes unreleased. It is a working defence for lab and test servers and an instrument for studying post-exploitation behaviour. It is **not** production-hardened: run it only on hosts you are prepared to restrict. See [Release History](Release-History) and [Evaluation Results](Evaluation-Results) for what is and is not proven.

---

## Start here

| I want to… | Go to |
|---|---|
| Understand the idea in five minutes | [The core idea](#the-core-idea) below, then [Architecture](Architecture) |
| Install KB and see it work | [Quick Start](Quick-Start) |
| Build from source and develop | [Getting Started](Getting-Started) |
| Understand how a process becomes SUSPICIOUS or BORDERLANDS | [Zone Model and Scoring](Zone-Model-And-Scoring) and [Behavior Engine](Behavior-Engine) |
| Know exactly what KB can do to a process | [Containment Model](Containment-Model) |
| Run and operate it day to day | [Operations Runbook](Operations-Runbook) and [Troubleshooting](Troubleshooting) |
| Look up a command, flag, file or socket | [Reference](#reference) |
| See the evidence it works (and where it does not) | [Evaluation Results](Evaluation-Results) |
| Contribute | [Contributing](Contributing) |
| Look something up by name | [Glossary](Glossary) and [FAQ](FAQ) |

---

## The core idea

Modern Linux defences share a blind spot: they see **individual events**, not **behavioral transitions**. An `execve` that follows a privilege change, inside an unexpected process lineage, after a burst of `mmap` calls, is an attack. The same `execve` in isolation is not.

KB therefore evaluates behaviour over time:

1. The **sensor** (`kb-core`, eBPF in Ring 0) observes exec, exit, system calls, credential changes, memory, network and file access, and turns them into per-process **evidence flags** and six weighted **dimension scores**.
2. The **behaviour engine** matches 19 rules over those flags and moves each process through a state machine (`SAFE → OBSERVED → SUSPICIOUS → BORDERLANDS → COMPROMISED`), which maps onto three **zones**.
3. The **control plane** (`kbd`, Go) stores state, applies policy, runs the beacon detector, and writes every decision to a SHA-256 hash-chained audit log.
4. **Containment** is a per-process level (0 to 4) written into a kernel map and enforced by BPF-LSM hooks on the process's next operation, gated by CPM and CWP. `TERMINATE` only kills after the sensor acknowledges.
5. The optional **AADS** swarm (`kb-aads`, Python/Ray) can *recommend* containment. `kbd` still applies every gate. Turn AADS off and deterministic enforcement keeps running.

```mermaid
flowchart TD
    K["Kernel activity"] --> S["kb-core: eBPF sensor and behaviour engine (C)"]
    S -->|"kbd.sock telemetry"| D["kb-control-plane: kbd (Go)"]
    D -->|"kbct.sock control pushes"| S
    D <-->|"kba.sock gRPC"| A["kb-aads: Ray swarm (Python), advisory"]
    D -->|"kba.sock gRPC, HTTP/SSE on 127.0.0.1"| O["Operators: kbctl, kb-tui, dashboard, kb-mcp"]
    C["kb-checker (Rust), currently held down"] -.->|"kbc.sock"| D
```

---

## Subsystems

| Subsystem | Folder | Language | Role | Wiki page |
|---|---|---|---|---|
| **kb-core** | `kb-core/` | C (eBPF CO-RE) | Sensor, behaviour engine, containment map, CPM/CWP gates | [kb-core](kb-core) |
| **kb-control-plane** | `kb-control-plane/` | Go | `kbd` daemon: IPC, L1/L2 store, policy, gRPC, HTTP/SSE, audit, beacon detector | [kb-control-plane](kb-control-plane) |
| **kb-aads** | `kb-aads/` | Python (Ray) | Judge/Jury/Executor consensus and agent swarm; PPO training code | [kb-aads](kb-aads) |
| **kb-op** | `kb-op/` | Go, Rust, TypeScript | `kbctl`, `kb-tui`, `kb-dashboard`, `kb-mcp` | [Operator Interfaces](Operator-Interfaces) |
| **kb-checker** | `kb-checker/` | Rust | Stateless integrity watchdog (**held down in 1.1**) | [kb-checker](kb-checker) |
| **scripts / packaging** | `scripts/`, `packaging/` | Bash, Python | Install, attack lab, dataset tooling, `.deb` and Arch packages | [Scripts and Tooling](Scripts-And-Tooling) |
| **docs** | `docs/` | Markdown | Specifications, ADRs, feature docs: the canonical source of truth | [Documentation Map](Documentation-Map) |

---

## Reference

| Area | Pages |
|---|---|
| **Contracts** | [Wire Protocol](Wire-Protocol) · [Event Contract](Event-Contract) · [Feature Schema](Feature-Schema) · [gRPC and HTTP API](API-Reference) |
| **Configuration and CLI** | [Configuration Reference](Configuration-Reference) · [kbctl Reference](kbctl-Reference) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) |
| **Kernel side** | [Kernel Hook Points](Kernel-Hook-Points) · [Cross-Kernel Portability](Cross-Kernel-Portability) |
| **Design** | [Storage and Audit](Storage-And-Audit) · [CPM and CWP](CPM-And-CWP) · [Exfiltration and Beacon Detection](Exfiltration-And-Beacon-Detection) · [Security Model](Security-Model) |
| **Research** | [Attack Lab](Attack-Lab) · [Evaluation Results](Evaluation-Results) · [Learned Policies](Learned-Policies) · [Research and Roadmap](Research-And-Roadmap) |

---

## Ground rules worth knowing up front

- **`docs/` in the repository is canonical.** This wiki is a navigable, curated view of it. When the wiki and `docs/` disagree, `docs/` wins; please fix the wiki ([Maintaining the Wiki](Maintaining-The-Wiki)).
- **Enforcement is deterministic and lives in `kbd` plus the sensor.** Agent output is advice. This is a design invariant, not a default.
- **`kb-checker` is intentionally down in 1.1** while its repair and the boot gate are finished. Do not document or assume it running. See [kb-checker](kb-checker).
- **Everything is Unix sockets, loopback-only HTTP.** There is no network listener beyond `127.0.0.1` (and the dedicated operator `sshd` on port 2222).

## Links

[Project site](https://pardhuvarmax.github.io/kernel-borderlands/) · [Repository](https://github.com/pardhuvarmax/kernel-borderlands) · [Releases](https://github.com/pardhuvarmax/kernel-borderlands/releases) · [Changelog](https://github.com/pardhuvarmax/kernel-borderlands/blob/main/CHANGELOG.md) · Preprint: [doi:10.20944/preprints202610.2818.v1](https://doi.org/10.20944/preprints202610.2818.v1) · License: GPL-3.0
