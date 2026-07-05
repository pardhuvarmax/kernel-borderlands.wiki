<html><head></head><body><h1>kb-core — eBPF Instrumentation Layer</h1>
<p><strong>Language:</strong> C (eBPF) · <strong>Primary Maintainer:</strong> Pardhu Varma — Systems &amp; Security · <strong>Collaborator:</strong> Karthik — Systems Integration &amp; Subsystem Testing</p>
<p>The kernel-level observability layer for Kernel Borderlands. Implements all 6 hook points via eBPF CO-RE programs (see [[Kernel Hook Points]] and [[Cross Kernel Portability]]).</p>
<h2>Structure</h2>
<pre><code>kb-core/
├── ebpf/                    Kernel-side eBPF C programs
│   ├── kb_process.bpf.c
│   ├── kb_syscall.bpf.c
│   ├── kb_privilege.bpf.c
│   ├── kb_file.bpf.c
│   ├── kb_network.bpf.c
│   ├── kb_memory.bpf.c
│   └── kbd_sensor.bpf.c     Unified object — all 6 hooks, one ring buffer
├── userspace/
│   ├── collectors/          Per-hook userspace loaders (standalone testing)
│   ├── sensor/               kbd_sensor.c — unified sensor entry point
│   ├── behavior/             kb_scoring.c — the Behavior Engine
│   └── bridge/               kb_bridge.c — IPC to the Go Control Plane
├── include/                 vmlinux.h, kb_scoring.h, shared headers
├── scripts/                 build.sh, clean.sh, test.sh, attach.sh
└── tests/                   Unit, integration, and simulation tests
</code></pre>
<h2>eBPF Programs (<code>ebpf/</code>)</h2>
<p>Rules for all programs in this directory:</p>
<ul>
<li>Must be CO-RE compatible (BTF required)</li>
<li>Use <code>BPF_MAP_TYPE_RINGBUF</code> for event emission</li>
<li>Minimal work in kernel — emit and return</li>
<li>No loops unless bounded</li>
</ul>

Program | Hook | Dimension | Weight
-- | -- | -- | --
kb_process.bpf.c | tracepoint:sched (exec/exit) | Process | 20%
kb_syscall.bpf.c | tracepoint:raw_syscalls:sys_enter | Syscall | 25%
kb_privilege.bpf.c | kprobe:commit_creds | Privilege | 20%
kb_file.bpf.c | tracepoint:syscalls:sys_enter_openat | File | 10%
kb_network.bpf.c | sys_enter_connect / sys_enter_bind | Network | 10%
kb_memory.bpf.c | sys_enter_mmap / sys_enter_mprotect | Memory | 15%
kbd_sensor.bpf.c | All of the above, unified | — | —


<p>See also: [[Zone Model And Scoring]], [[Wire Protocol]], [[Event Contract]], [[Kernel Hook Points]], [[Cross Kernel Portability]].</p></body></html>