<html><head></head><body><h1>Kernel Borderlands (KB)</h1>
<p><strong>Behavioral Defense at Ring Zero</strong></p>
<p>Kernel Borderlands (KB) is a kernel-level runtime defense framework designed to detect, classify, and contain anomalous process behavior directly at <strong>Ring 0</strong> on Linux systems. Rather than relying solely on signatures or predefined rules, KB continuously observes kernel telemetry through <strong>eBPF instrumentation</strong>, constructs behavioral context, and coordinates an intelligent multi-agent defense architecture capable of adaptive runtime response.</p>
<p>The project combines kernel observability, behavioral analytics, distributed agent orchestration, reinforcement learning, and modern systems programming into a unified security platform intended for research, experimentation, and next-generation host defense.</p>
<p><img src="https://img.shields.io/badge/Linux-5.8+-black?logo=linux" alt="Linux-Kernel">
<img src="https://img.shields.io/badge/eBPF(C)-CO--RE-blue" alt="eBPF">
<img src="https://img.shields.io/badge/libbpf-Latest-purple" alt="libbpf">
<img src="https://img.shields.io/badge/Go-Control--Plane-00ADD8?logo=go" alt="Go">
<img src="https://img.shields.io/badge/Python-AADS-3776AB?logo=python" alt="Python">
<img src="https://img.shields.io/badge/Status-Active-success" alt="Status">
<img src="https://img.shields.io/badge/License-AGPLv3-blue" alt="License"></p>
<hr>
<h2>Start Here</h2>

I want to... | Go to
-- | --
Set up a dev environment | [[Getting Started]]
Understand the overall system design | [[Architecture]]
See which kernel events KB monitors | [[Kernel Hook Points]]
Understand how KB runs on different kernels | [[Cross Kernel Portability]]
Understand the wire protocol between kb-core and kb-control-plane | [[Wire Protocol]]
Understand scoring, zones, and enforcement | [[Zone Model And Scoring]]
Understand the locked event contract | [[Event Contract]]
Read about a specific subsystem | See table below
See who owns what | [[Team]]
Contribute | [[Contributing]]
Project Page | [Kernel Borderlands Website](https://pardhuvarmax.github.io/kernel-borderlands/)


<hr>
<h2>The Core Idea</h2>
<p>Modern Linux defenses share a blind spot: they see individual events, not <strong>behavioral transitions</strong>. An <code>execve</code> following a privilege escalation inside an unexpected process lineage after a burst of <code>mmap</code> calls is an attack. The same <code>execve</code> in isolation is not.</p>
<p>KB evaluates behavior across <strong>six weighted dimensions</strong> (process, syscall, privilege, file, network, memory), smooths the result over time, and classifies every tracked process into one of three <strong>execution zones</strong> — see [[Zone Model And Scoring]] for the full model.</p>
<pre><code>Kernel Activity
      │
      ▼
eBPF Instrumentation (Ring 0)  ──►  kb-core
      │
      ▼
Control Plane (kbd)            ──►  kb-control-plane
      │
      ▼
Autonomous Agent Defense Swarm ──►  kb-aads   (optional, advisory)
      │
      ▼
Operator Interfaces            ──►  kb-dashboard / kbctl / kb-tui / kb-mcp
</code></pre>

<hr>
<h2>Subsystems Reference</h2>

| Subsystem | Folder | Language | Description |
|---|---|---|---|
| [[kb-core]] | `kb-core/` | C (eBPF) | Kernel instrumentation and Ring 0 telemetry collector. |
| [[kb-control-plane]] | `kb-control-plane/` | Go | Userspace control daemon managing states, logs, and policies. |
| [[kb-aads]] | `kb-aads/` | Python | Autonomous agent swarm running local model-voting loops. |
| [[kb-dashboard]] | `kb-op/kb-dashboard/` | React / TS | Browser-based dashboard showing live process swarm D3 graph. |
| [[kb-tui]] | `kb-op/kb-tui/` | Go | SSH-accessible terminal user interface console on port 2222. |
| [[kb-mcp]] | `kb-op/kb-mcp/` | Go / Rust | Standard Model Context Protocol host for AI tool integration. |
| [[kb-checker]] | `kb-checker/` | Rust | System safety and component integrity checker. |

<hr>
<h2>Project Status</h2>
<p>KB is <strong>under active development</strong>. Every subsystem below is functional to varying degrees; none should be assumed production-hardened. Check each subsystem's wiki page and README for current status markers (<code>in dev</code> / <code>live</code>).</p>
<h2>Quick Links</h2>
<ul>
<li>Primary technical whitepaper: <code>docs/project/KB.pdf</code></li>
<li>Condensed synopsis: <code>docs/project/KB_Synopsis-1.pdf</code></li>
<li>Code of Conduct: <code>CODE_OF_CONDUCT.md</code></li>
<li>License: GNU AGPLv3</li>
</ul></body></html>