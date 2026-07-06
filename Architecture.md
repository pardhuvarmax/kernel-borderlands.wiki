<html><head></head><body><h1>Architecture</h1>
<p>Kernel Borderlands is built in <strong>four strict layers</strong>. Each layer communicates only with its immediate neighbors, limiting blast radius in the event of component failure. The AADS layer (Layer 3) is optional and advisory — deterministic enforcement continues without it.</p>
<pre><code>┌─────────────────────────────────────────────┐
│ Layer 1 — eBPF Observability (Ring 0)        │  C · eBPF
├─────────────────────────────────────────────┤
│ Layer 2 — Control Plane (kbd daemon)         │  Go
├─────────────────────────────────────────────┤
│ Layer 3 — AADS (Judge / Jury / Executor)     │  Python  (optional)
├─────────────────────────────────────────────┤
│ Layer 4 — Operator Interface                 │  React · Go
└─────────────────────────────────────────────┘
</code></pre>
<h2>Two Engineering Pillars</h2>
<p>KB is architecturally centered on two foundational components:</p>
<ul>
<li><strong>kb-core</strong> — the systems and runtime foundation (eBPF + native behavioral scoring).</li>
<li><strong>kb-aads</strong> — the AADS subsystem, the intelligence layer.</li>
</ul>
<p>All remaining subsystems (<code>kb-control-plane</code>, <code>kb-checker</code>, <code>kb-dashboard</code>, <code>kb-tui</code>, <code>scripts</code>) extend, orchestrate, validate, or provide operational interfaces for these two.</p>
<pre><code>                           Kernel Borderlands

                    ┌─────────────────────────────┐
                    │          kb-core            │
                    │ Systems Runtime &amp; eBPF       │
                    │ Framework                    │
                    └─────────────┬───────────────┘
                                  │
                ┌─────────────────┴─────────────────┐
                │                                   │
                ▼                                   ▼
        kb-aads                           kb-control-plane
 Autonomous Agentic                  Orchestration &amp; Communication
  Defense System                            Services
                │                                   ▲
                └───────────────┬───────────────────┘
                                │
                                ▼
                         Agent Coordination
                         Policy Execution
                         Event Processing
                                │
                                ▼
                         kb-checker
                  Validation &amp; Safety Engine
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
         kb-dashboard                      kb-tui
   Dashboard &amp; Visualization       Terminal User Interface

                                ▲
                                │
                           scripts
            Development Automation &amp; Testing
</code></pre>
<h2>Layer 1 — eBPF Observability (Ring 0)</h2>
<p>eBPF programs are loaded into the kernel and verified by the kernel's built-in verifier (guaranteed safe: no crashes, no unbounded loops). Six hook points capture the full behavioral surface of every process:</p>
<ul>
<li><code>tracepoint:syscalls</code> — all syscall entry/exit</li>
<li><code>tracepoint:sched</code> — fork, exec, exit events</li>
<li><code>kprobe:commit_creds</code> — privilege changes</li>
<li><code>bpf_lsm</code> — file access (LSM hooks)</li>
<li><code>tracepoint:net</code> — network activity</li>
<li><code>kprobe:mmap_region</code> — memory mapping</li>
</ul>
<p>Events are emitted via a shared perf/ring buffer for zero-copy delivery to userspace. See [[Kernel Hook Points]] for the full (including proposed) hook inventory, and [[kb-core]] for implementation detail.</p>
<h2>Layer 2 — Control Plane (<code>kbd</code>)</h2>
<p>The Go daemon (<code>kbd</code>) is the privileged userland process mediating between the eBPF layer and everything above it:</p>
<ul>
<li>Consumes ring-buffer events over a Unix Domain Socket bridge from <code>kbd_sensor</code>.</li>
<li>Maintains a <strong>dual-tier state topology</strong>: an L1 lock-free in-memory cache (authoritative for enforcement, ~30–50ns access) backed by an async L2 embedded SQLite WAL store (durable, auditable, never on the hot path).</li>
<li>Evaluates YAML-defined operator policies.</li>
<li>Exposes a gRPC-over-UDS/TCP API.</li>
<li>Performs a cold-start recovery sweep (<code>Restore()</code>) rebuilding L1 from L2 before the eBPF ingestion hook goes live.</li>
<li>Writes a SHA-256 hash-chained, tamper-evident audit log.</li>
</ul>
<p>All enforcement actions are authorized and executed exclusively through this layer. See [[kb-control-plane]] and the design rationale in <code>docs/shared-docs/ADR/ADR-1.md</code> (Two-Tier In-Process Storage Architecture).</p>
<h2>Layer 3 — AADS (optional, advisory)</h2>
<p>The Autonomous Agentic Defense System reasons over KB's behavioral stream using a <strong>Judge → Jury → Executor</strong> pipeline, backed by a wider swarm of specialized sub-agents (Patroller, Hunter, Healer, Containment Militia, Signal Relays). Agents coordinate over a brokerless ZeroMQ mesh and a Kafka event bus, using Protocol Buffers–encoded messages.</p>
<p><strong>No enforcement action may be taken solely on the basis of an agent recommendation without corresponding policy authorization.</strong> Disable AADS entirely and deterministic enforcement keeps running unaffected. See [[kb-aads]].</p>
<h2>Layer 4 — Operator Interface</h2>
<p>Three independent surfaces for watching and steering the system — none is required for the others to work:</p>
<ul>
<li><strong>kb-dashboard</strong> — React + TypeScript, real-time zone distribution, per-process scores, D3.js force-graph swarm topology, over WebSockets.</li>
<li><strong>kbctl</strong> — Go/Cobra CLI exposing the full gRPC API for scripted management.</li>
<li><strong>kb-tui</strong> — SSH-accessible terminal interface (Bubble Tea + Wish), for headless/incident-response use.</li>
</ul>
<p>See [[kb-dashboard]] and [[kb-tui]].</p>
<h2>Enforcement Ladder</h2>

Zone | Score | Action
-- | -- | --
Safe | 0–39 | Passive observation only
Suspicious | 40–74 | seccomp network filter applied (<1ms); AADS Judge notified
Borderlands | 75–100 | Namespace isolation + cgroup v2 throttling (<5ms P99); SIGKILL available if policy authorizes


<p>See also: [[Zone Model And Scoring]], [[Wire Protocol]], [[Event Contract]].</p></body></html>