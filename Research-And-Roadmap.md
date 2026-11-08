# Research and Roadmap

## Paper and citation

**Kernel Borderlands: An eBPF-Based Behavioral Detection and Multi-Agent Containment Architecture for Linux Server Workloads.** Konduru, Kandukoori, Kanne, Karedla. *Preprints*, October 2026. [doi:10.20944/preprints202610.2818.v1](https://doi.org/10.20944/preprints202610.2818.v1). BibTeX/CFF: `CITATION.bib`, `CITATION.cff`.

v1 describes release **1.0.0**. Its learned-policy figures are being re-evaluated on sensor-derived data (see [Learned Policies](Learned-Policies)); **v2 will report those and real-exploit results**, followed by a journal submission. Treat v1's RL accuracy figures as superseded.

## What KB claims to be

An open-source research prototype: a working defence for lab and test servers and an instrument for studying post-exploitation behaviour, with every reported result reproducible from the repository ([Evaluation Results](Evaluation-Results)).

## Roadmap

Status as published on the project site, updated for the latest repository state.

| Area | Item | Status |
|---|---|---|
| Enforcement | TERMINATE kill confirmed by the sensor's acknowledgement | **done** |
| Detection | all behaviour-rule evidence flags; process-tree evidence; destination identity; byte and process counters | **done** |
| Learning | label leak found; leak-free training table; baselines on held-out data | **done** |
| Detection | timing signal for C2 beacons (`timing_entropy`, schema v7) | **built; beacons still not separable** |
| Evaluation | LID-DS 2021 real-exploit captures | in progress (13/15 images build) |
| Learning | retrain PPO on sensor-derived features; evaluate through the serving path; then **shadow mode** | next |
| Detection | calibrated SUSPICIOUS alerts (cut the benign lookalike rate) | next |
| Evaluation | seven-day benign server baseline; comparison with other eBPF tools (Falco, Tetragon) on the same runs | next |
| Performance | overhead re-run on the current build | next |
| Integrity | repair `kb-checker` and the boot gate that stops the swarm on a failed audit | next |
| Release | freeze 1.2.0 | next |
| Research | preprint v2, then journal submission | next |

## Longer-term and design-stage ideas

| Idea | Where |
|---|---|
| RL/LLM assignment per agent role, JJE "courthouse" oversight, tool-calling Hunter | `docs/development/control-aads/aads-intelligence-roadmap.md` |
| Shared mutable swarm state (`SwarmMemory` actor) | `ray-shared-mutable-state.md` |
| Multi-node Ray with mTLS | deferred (Phase 3.5 of the AADS plan) |
| Resource management at scale (CPU/memory per subsystem) | `docs/architecture/resource_management_roadmap.md` (direction, not behaviour) |
| Centralised key management / SSH CA for operator access | `control-plane-catalog.md` §2.12 |
| More kernel hooks (execveat, tcp_connect, udp_sendmsg, module/ftrace integrity) | [Kernel Hook Points](Kernel-Hook-Points#proposal-backlog-not-implemented) |
| CVE-reproduction provenance (KB-LVA) | none lab-validated yet; `docs/development/attack-lab-cve-repro/` |
| Two-year goals | `docs/project/kbgoal2yrs.md` |
| **NOMAD**: independent hardware appliance for attestation and fencing outside the software trust boundary | **separate repository** (`github.com/pardhuvarmax/the-nomad`), owned by a dedicated hardware sub-team; no longer documented in this repo |

## Open research questions

1. Can any sensor-derived feature separate a scripted beacon from a benign heartbeat at the same cadence, size and ports, or is context (destination reputation, process lineage) required?
2. How low can the SUSPICIOUS false-positive rate go on admin-heavy hosts without losing recall?
3. Do learned policies, evaluated honestly through the serving path, add anything over deterministic rules? Ablate before claiming.
4. What does real-exploit data (LID-DS) say about `bytes_sent_kib`, which scripted loopback payloads could not exercise?
5. What is the overhead of the full current hook set, including the opt-in byte counter?

## Related

[Evaluation Results](Evaluation-Results) · [Learned Policies](Learned-Policies) · [Release History](Release-History)
