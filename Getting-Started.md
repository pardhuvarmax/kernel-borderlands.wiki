<html><head></head><body><h1>Getting Started</h1>
<p>This page merges <code>docs/getting-started/installation.md</code> and <code>requirements.md</code>. Start here if you're setting up a new development machine; refer to the requirements section to confirm your environment meets the minimums before building.</p>
<h2>Supported Platforms</h2>
<ul>
<li>Ubuntu 22.04+ (⭐ primary development platform: 24.04 LTS)</li>
<li>Arch Linux</li>
<li>Other modern Linux distributions (may require package adjustments)</li>
</ul>
<p>Windows and macOS are <strong>not supported</strong> for kernel development — they may be used for frontend or documentation work only.</p>
<h2>Required Software</h2>

Component | Version
-- | --
Git | Latest
Python | 3.11+
Go | 1.23+
Node.js | 20+
Rust | Stable
Clang/LLVM | 18+
Make | Latest


<h2>Full Software Stack Reference</h2>
&lt;details&gt;
&lt;summary&gt;Click to expand the complete technical requirements list&lt;/summary&gt;
<p><strong>eBPF / Kernel (C)</strong></p>
<pre><code>Kernel 5.8+ with BTF support
libbpf (latest stable)
bpftool
clang/LLVM 12+
linux-headers matching kernel version
CO-RE, BTF
</code></pre>
<p><strong>Control Plane (Go)</strong></p>
<pre><code>Go 1.21+
gRPC + protobuf
SQLite (process state store, L2)
Cobra CLI framework
YAML parser (policy engine)
SHA-256 (audit chain hashing)
</code></pre>
<p><strong>Containment Primitives</strong></p>
<pre><code>Linux Namespaces (mnt, net, user)
Seccomp (libseccomp)
Cgroup v2
prctl(), setns(), SIGKILL
</code></pre>
<p><strong>AADS (Python)</strong></p>
<pre><code>Python 3.11+, asyncio
gRPC + protobuf, Pydantic, FastAPI
Ray RLlib 2.x, stable-baselines3, Gymnasium, PyTorch 2.x
ZeroMQ (agent-to-agent, brokerless mesh), gRPC-over-UDS (Control Plane ↔ AADS)
Hugging Face Transformers 4.x, PEFT (LoRA/QLoRA), bitsandbytes, TRL, Accelerate
</code></pre>
<p><strong>Messaging &amp; Infra</strong> <em>(no external broker — ZeroMQ mesh + gRPC-over-UDS by design; see [[Architecture]])</em></p>
<pre><code>ZeroMQ (brokerless agent mesh)
Redis (shared state / pheromone trails)
SQLite 3.x
Docker + Docker Compose (local dev, non-messaging services only)
</code></pre>
<p><strong>Dashboard (React + TS)</strong></p>
<pre><code>Node.js 20+, React 18+, TypeScript 5+, Vite
Tailwind CSS, shadcn/ui, Recharts, D3.js, Lucide React
WebSockets, React Query, Zustand
</code></pre>
<p><strong>Security &amp; Governance</strong></p>
<pre><code>Custom RBAC, JWT auth, TLS 1.3
SHA-256 chained, append-only audit logs
</code></pre>
<p><strong>DevOps</strong></p>
<pre><code>Git, Docker + Docker Compose
Go testing + testify, pytest, Jest + RTL
</code></pre>
&lt;/details&gt;
<p>See also: [[Architecture]], [[kb-core]], [[kb-control-plane]], [[kb-aads]].</p></body></html>