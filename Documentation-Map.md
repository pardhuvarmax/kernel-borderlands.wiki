# Documentation Map

The repository's `docs/` directory is the **canonical source of truth**; this wiki is a curated, navigable view of it. Use this page to jump from a wiki topic to the document that owns it.

**Precedence when documents disagree:** `docs/specifications/` → `docs/architecture/` → `docs/development/` → `docs/features/` → source code → general knowledge. If code and docs disagree, report the discrepancy rather than silently choosing.

## By directory

| Directory | Contains | Wiki counterpart |
|---|---|---|
| `docs/getting-started/` | `installation.md`, `requirements.md` | [Getting Started](Getting-Started), [Quick Start](Quick-Start) |
| `docs/architecture/` | `boot_sequence_spec.md`, `cross-kernel-portability.md`, `enabling-bpf-lsm.md`, `hookpoints.md`, `kbd-contracts.md`, `kb-core_system_requirements.md`, `resource_management_roadmap.md` | [Sockets and Boot Sequence](Sockets-And-Boot-Sequence), [Cross-Kernel Portability](Cross-Kernel-Portability), [Kernel Hook Points](Kernel-Hook-Points), [Event Contract](Event-Contract) |
| `docs/specifications/` | system specification (largest, ~65 KB), operator interfaces, eBPF rate limiting, safety & integrity | [Architecture](Architecture), [Zone Model and Scoring](Zone-Model-And-Scoring), [kb-checker](kb-checker) |
| `docs/features/` | `CPM.md`, `cpm-implementation.md`, `CWP.md`, `gap-work.md` | [CPM and CWP](CPM-And-CWP), [Containment Model](Containment-Model) |
| `docs/development/core-control/` | `wire-protocol.md`, `behavior-engine.md`, `dynamic-rules.md`, `control-plane-catalog.md`, `ipc-v3-wiring.md`, `kba_uds_binding_spec.md`, `process-counters-design.md`, `tls-plaintext.md`, `in-context-mitigation.md`, struct/wire update notes | [Wire Protocol](Wire-Protocol), [Behavior Engine](Behavior-Engine), [kb-control-plane](kb-control-plane) |
| `docs/development/control-aads/` | AADS plan, intelligence roadmap, Ray walkthrough, shared state, exfil detection, **learned-policy retraining**, events-ingestion gap, UDS verification | [kb-aads](kb-aads), [Learned Policies](Learned-Policies), [Exfiltration and Beacon Detection](Exfiltration-And-Beacon-Detection) |
| `docs/development/adr/` | architecture decision records (ADR-1: two-tier storage) | [Storage and Audit](Storage-And-Audit) |
| `docs/development/` (loose) | `developer-commands.md`, `full-pipeline-run-guide.md`, `git-authorship.md`, `attack-lab-lidds-setup.md`, `Attack-LabTest-Suite.md`, `attack-lab-cve-repro/`, `automated_signatures_deployment.md`, `SSH-Hardening&MCP-Metrics.md`, `worksheet.md` | [Getting Started](Getting-Started), [Attack Lab](Attack-Lab), [Contributing](Contributing) |
| `docs/reports/` | dated engineering reports per subsystem; `repository-analysis-2026-08-27.md`; `kb-aads/containment-rl-2026-08-02.md` | [Release History](Release-History) |
| `docs/project/` | team, goals, GitHub discussion welcome, whitepaper | [Team](Team), [Research and Roadmap](Research-And-Roadmap) |
| `docs/emergency-backup/` | contingency: self-contained per-subsystem write-ups (`kb-cp`, `kb-core`, `kb-op`, `kb-aads`) so each contributor could continue independently. Skip unless needed | n/a |
| `docs/index.html`, `docs/assets/` | the GitHub Pages project site | n/a |

## Per-subsystem READMEs

`kb-core/README.md` · `kb-control-plane/README.md` · `kb-aads/README.md` (plus per-package READMEs) · `kb-checker/README.md` · `kb-op/README.md` · `config/README.md` · `scripts/README.md` and `scripts/attack-lab/README.md` · `packaging/README.md` · `datasets/README.md`.

## Other top-level material

`README.md` · `CHANGELOG.md` · `CONTRIBUTING.md` · `SECURITY.md` · `CODE_OF_CONDUCT.md` · `CITATION.cff` / `CITATION.bib` · `LICENSE` (GPL-3.0) · `latex/field-manual/` (install, CLI reference and demonstration runbook; PDFs in `dist/`) · `latex/paper/` (the paper).

## Known doc drift (as of the sync date)

Worth knowing so you do not trust a stale sentence:

| Where | Drift | Truth |
|---|---|---|
| Project site and older docs | "score ≥ 75 means BORDERLANDS" | zones come from the behaviour state machine; the score is advisory ([Zone Model and Scoring](Zone-Model-And-Scoring)) |
| `docs/specifications/…` §8 | exfil entropy over packet sizes, threshold 6.8 | implemented: connection-interval entropy (1.2) and connection-frequency CUSUM ([details](Exfiltration-And-Beacon-Detection)) |
| `wire-protocol.md` footer | lists msg 10 under `kbd.sock` | acks return on `kbct.sock` |
| `behavior-engine.md` | lists the original 13 rules | 19 rules exist |
| `kb-events-swarm-ingestion-gap.md` | says no agent consumes KB events | the live pipeline now does |
| Architecture docs vs project site | kernel "5.8+" vs "5.10+" | plan for 5.15+ ([Cross-Kernel Portability](Cross-Kernel-Portability)) |
| `SECURITY.md` | supported versions list v1.0.x | current packaged line is 1.1.0 |
| `kb-core` sources | some SPDX headers say GPL-2.0 | project licence is GPL-3.0 (`LICENSE`) |
| `docs/getting-started/installation.md` "Next Steps" | points at `development.md`, `architecture.md`, `contributing.md`, which do not exist | use `docs/development/`, `docs/architecture/` and the root `CONTRIBUTING.md` |
| Per-comm `suspicious`/`borderlands` in `policy.yaml` | described as tunable per process | parsed but not consumed; `auto_terminate` and `auto_namespace_on_exfil_beacon` are |

## Related

[Maintaining the Wiki](Maintaining-The-Wiki) · [Contributing](Contributing)
