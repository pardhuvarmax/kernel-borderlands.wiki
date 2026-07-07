# Team Kernel Borderlands
 
| Member | Roll No. |
|---|---|
| K. Pardhu | 2311CS040089 |
| K. Tejaswini | 2311CS040077 |
| K. Karthik | 2311CS040080 |
| K. Rupa Yeshvitha | 2311CS040082 |
 
Kernel Borderlands is developed collaboratively across Linux kernel development, systems programming, eBPF, AI, cybersecurity, distributed systems, backend engineering, frontend development, and UX.
 
## Ownership Model
 
Each major subsystem has a **Primary Maintainer**, responsible for architecture, implementation, documentation, testing, and long-term maintenance. **Collaborators** contribute cross-domain expertise, integration, testing/validation, and feature implementation.
 
## Subsystem Ownership
 
| Subsystem | Primary Maintainer | Domain | Collaborator(s) |
|---|---|---|---|
| **kb-core** | Pardhu Varma | Systems & Security | Karthik — Systems Integration & Subsystem Testing |
| **kb-aads** | Karthik | AI & Agentic Systems | Pardhu Varma — ML & Systems |
| **kb-control-plane** | Tejaswini | Defensive Security, Control & Communication Pipelines | Pardhu Varma — Security & gRPC Support |
| **kb-checker** | Pardhu Varma | Systems & Security (Rust) | Tejaswini — Defensive Security |
| **kb-dashboard** | Rupa | Design & Frontend | Tejaswini — Frontend & Backend |
| **kb-tui** | Tejaswini | Golang & TUI Design | Rupa — TUI Design & CLI Tooling |
| **kb-mcp** | Tejaswini | Golang & API Pipelines | Pardhu Varma — Systems Integration |
| **scripts** | Karthik | Testing & Offensive Security | Pardhu Varma, Tejaswini, Rupa |
 
## Engineering Domains
 
| Domain | Lead |
|---|---|
| Systems Architecture | Pardhu Varma |
| Linux Kernel Development | Pardhu Varma |
| eBPF Framework | Pardhu Varma |
| Runtime Infrastructure | Pardhu Varma |
| Rust Systems Development | Pardhu Varma |
| AI & Agentic Systems | Karthik |
| Autonomous Defense Systems | Karthik |
| Offensive Security Research | Karthik |
| Testing & Attack Simulation | Karthik |
| Control Plane Architecture | Tejaswini |
| Distributed Communication | Tejaswini |
| Defensive Security | Tejaswini |
| Terminal User Interface | Tejaswini |
| Dashboard Architecture | Rupa |
| Frontend Engineering | Rupa |
| UI/UX Design | Rupa |
| CLI & Terminal Experience | Rupa |
 
## Responsibility Model
 
**Primary Maintainers** own: technical architecture and subsystem design, long-term maintenance, feature planning, code quality and review, documentation, testing strategy, performance optimization, and release readiness.
 
**Collaborators** contribute: cross-subsystem integration, feature implementation, domain-specific expertise, testing and validation, documentation improvements, performance optimization, and collaborative development.
 
See also: [[Contributing]], `docs/project/kb-team.md` (source document, includes full architecture diagram).