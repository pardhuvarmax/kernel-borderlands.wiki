# Team Kernel Borderlands

Four engineers, Department of Cybersecurity, Malla Reddy University, Hyderabad. The project spans Linux kernel and eBPF development, distributed systems, reinforcement learning, security research and operator tooling.

| Member | Role | Focus | Subsystems | GitHub |
|---|---|---|---|---|
| **Pardhu Sri Rushi Varma Konduru** | Project Lead · Systems & Security Engineering | System design · performance optimisation & architectures | `kb-core`, `kb-checker` & cross-operational subsystems | [pardhuvarmax](https://github.com/pardhuvarmax) |
| **Tejaswini Kandukoori** | Subsystem Lead · Control Plane & Pipelines Engineering | Control design & cross-system integrations · IPC & networking | `kb-control-plane` & socket communications | [Tejaswini4119](https://github.com/Tejaswini4119) |
| **Karthik Kanne** | Subsystem Lead · Adversarial Testing & AI Engineering | AI pipelines & agentic development · security & infrastructure testing | `kb-aads`, scripts & cross-operational subsystems | [karthik21002](https://github.com/karthik21002) |
| **Rupa Yeshvitha Karedla** | Subsystem Lead · Technical & Operational Communications · Interface Engineering | User-end design & development · API & developer tooling | `kb-op`, configurations & policy management | [Rupakaredla](https://github.com/Rupakaredla) |

(Source: the project site's team section. Individual LinkedIn/ORCID links are on the [site](https://pardhuvarmax.github.io/kernel-borderlands/).)

## Ownership model

Each subsystem has a **primary maintainer** responsible for architecture, implementation, documentation, tests and long-term maintenance, and **collaborators** who contribute cross-domain expertise, integration and validation. Cross-subsystem changes should loop in both owners.

| Subsystem | Primary maintainer | Collaborator(s) |
|---|---|---|
| kb-core | Pardhu | Karthik (systems integration, subsystem testing) |
| kb-control-plane | Tejaswini | Pardhu (security, gRPC) |
| kb-aads | Karthik | Pardhu (ML and systems) |
| kb-checker | Pardhu | Tejaswini (defensive pipeline integration) |
| kb-op: kbctl, dashboard, CLI tooling, operator infra | Rupa | Tejaswini (frontend/backend, operator auth, SSH) |
| kb-op: kb-tui | Pardhu (ratatui design and architecture) with Rupa (TUI design, CLI tooling) | Tejaswini (operator auth pipelines, SSH management) |
| kb-mcp | Tejaswini | Pardhu (systems integration) |
| scripts and attack lab | Karthik | Pardhu (safety-check validation), Tejaswini (defensive implementation), Rupa (environment and dataset processing) |
| configuration and policy management | Rupa | all |

> Ownership statements in subsystem READMEs differ in detail (for example the TUI, which was reassigned over time). When in doubt, ask in an issue; this table follows the READMEs and the project site as of the sync date.

## Engineering domains

| Domain | Lead |
|---|---|
| Systems architecture, Linux kernel, eBPF, runtime infrastructure, Rust systems | Pardhu |
| Control-plane architecture, distributed communication, defensive security | Tejaswini |
| AI and agentic systems, autonomous defence, offensive-security research, testing and attack simulation | Karthik |
| Interface engineering, dashboard architecture, frontend, UI/UX, CLI experience, policy tooling | Rupa |

## Responsibility model

**Primary maintainers** own technical architecture and subsystem design, long-term maintenance, feature planning, code quality and review, documentation, testing strategy, performance and release readiness. **Collaborators** contribute integration, features, domain expertise, testing and validation, documentation improvements and performance work.

## Citing the project

Konduru, P.S.R.V.; Kandukoori, T.; Kanne, K.; Karedla, R.Y. *Kernel Borderlands: An eBPF-Based Behavioral Detection and Multi-Agent Containment Architecture for Linux Server Workloads.* Preprints, 2026. [doi:10.20944/preprints202610.2818.v1](https://doi.org/10.20944/preprints202610.2818.v1). Machine-readable: `CITATION.cff`, `CITATION.bib`.

## Contact

Maintainers: `teamkbdevelopers@gmail.com`. Security reports: see [Security Model](Security-Model#reporting-vulnerabilities). See also [Contributing](Contributing) and `docs/project/kb-team.md`.
