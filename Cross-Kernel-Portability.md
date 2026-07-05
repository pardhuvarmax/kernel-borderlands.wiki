<html><head></head><body><h1>Cross-Kernel Portability</h1>
<p>KB is designed to run on any Linux kernel offering sufficient eBPF support, without maintaining kernel-specific builds. This is achieved through <strong>BPF Compile Once – Run Everywhere (CO-RE)</strong>, <strong>BTF (BPF Type Format)</strong>, <strong>libbpf</strong>, runtime capability detection, and capability-based fallbacks. KB targets <strong>kernel capabilities</strong>, not specific kernel version numbers.</p>
<h2>Compile Once – Run Everywhere (CO-RE)</h2>
<p>Traditional eBPF programs hardcode kernel memory layout assumptions, e.g.:</p>
<pre><code class="language-c">task-&gt;real_parent-&gt;tgid
</code></pre>
<p>This assumes <code>real_parent</code> exists at a fixed offset and <code>task_struct</code>'s layout is stable — assumptions that break whenever kernel developers reorganize internal structures.</p>
<p>CO-RE eliminates the dependency: instead of embedding offsets, LLVM emits <strong>relocation records</strong> (structure name, field name, type info). At load time, <code>libbpf</code> resolves these relocations against the <em>target</em> kernel's BTF metadata.</p>
<p><strong>Always use CO-RE accessors, never direct dereferences:</strong></p>
<pre><code class="language-c">// Incorrect — direct pointer dereference, offset baked in at compile time
task-&gt;real_parent-&gt;tgid;

// Correct — offset resolved at load time via BTF
BPF_CORE_READ(task, real_parent, tgid);
</code></pre>
<h2>BTF (BPF Type Format)</h2>
<p>BTF exposes compact, semantic kernel type metadata (field names, offsets, sizes, types) that <code>libbpf</code> uses to resolve CO-RE relocations before the verifier runs. Without BTF, CO-RE relocation cannot occur and CO-RE programs cannot be safely loaded.</p>
<p>BTF discovery order at startup:</p>
<ol>
<li><code>/sys/kernel/btf/vmlinux</code></li>
<li>Configured external BTF directory</li>
<li>Bundled BTF archive</li>
<li>→ Abort initialization if none found</li>
</ol>
<h2>Runtime Feature Detection (not just version numbers)</h2>
<p>Kernel version alone is insufficient — enterprise distributions frequently backport functionality without bumping the reported version:</p>

Distribution | Reported Kernel | Effective Capability
-- | -- | --
Ubuntu 22.04 | 5.15 LTS | Modern CO-RE support
RHEL 9 | 5.14 | Extensive enterprise backports
Amazon Linux 2023 | 6.x | Modern eBPF feature set


<h2>Runtime Initialization Sequence</h2>
<pre><code>Process Startup (kbd)
        │
        ▼
Load Configuration &amp; Module Manifests
        │
        ▼
Detect Host Environment (kernel, arch, distro, privileges)
        │
        ▼
Discover BTF  ──── not found ────► Abort
        │ found
        ▼
Load CO-RE Objects (open skeletons, parse ELF + relocations)
        │
        ▼
Probe Kernel Capabilities (prog types, map types, helpers, LSM/tracing/XDP, ring buf)
        │
        ▼
Build Capability Profile
        │
        ▼
Module Compatibility Pass (requirements vs. detected capabilities)
        │
        ▼
Resolve Fallbacks (LSM→fentry→tracepoint→kprobe, RingBuf→PerfBuffer)
        │
        ▼
Apply CO-RE Relocations
        │
        ▼
Verifier Preparation (maps, links, globals)
        │
        ▼
Kernel Verification  ──── failed ────► Log Failure &amp; Exit
        │ passed
        ▼
Attach eBPF Programs (tracepoints, kprobes, LSM, XDP)
        │
        ▼
Runtime Ready → Begin Telemetry Collection
</code></pre>
<h2>Portability Guidelines for New Modules</h2>
<p><strong>Mandatory:</strong></p>
<ul>
<li>Use CO-RE relocation helpers (<code>BPF_CORE_READ</code>, etc.)</li>
<li>Avoid hardcoded kernel offsets</li>
<li>Probe optional kernel features before use</li>
<li>Declare module capability requirements</li>
<li>Provide fallbacks whenever technically feasible</li>
<li>Assume vendor kernels may differ from upstream</li>
<li>Target capabilities, not kernel versions</li>
</ul>
<p><strong>Prohibited:</strong></p>
<ul>
<li>Hardcoded structure offsets</li>
<li>Direct kernel pointer dereferencing</li>
<li>Version-only compatibility checks</li>
<li>Architecture-specific assumptions</li>
<li>Compile-time selection of kernel implementations</li>
</ul>
<p>See also: [[Kernel Hook Points]], [[kb-core]].</p></body></html>