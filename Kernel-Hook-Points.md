<html><head></head><body><h1>Kernel Hook Points</h1>
<p>KB's eBPF instrumentation layer (<code>kb-core/ebpf/</code>) currently implements <strong>six hook points</strong>, one per behavioral dimension (see [[Zone Model And Scoring]]). Events are emitted into a shared ring buffer for zero-copy delivery to userspace (<code>kbd_sensor</code>).</p>
<h2>Implemented Hooks</h2>

Hook | Type | Dimension | Weight | Source file
-- | -- | -- | -- | --
Process lifecycle (fork/exec/exit) | tracepoint:sched | PROCESS | 20% | kb_process.bpf.c
Syscall entry | tracepoint:raw_syscalls:sys_enter | SYSCALL | 25% | kb_syscall.bpf.c
Credential commit | kprobe:commit_creds | PRIVILEGE | 20% | kb_privilege.bpf.c
Sensitive file open | tracepoint:syscalls:sys_enter_openat (LSM planned) | FILE | 10% | kb_file.bpf.c
Network connect/bind | tracepoint:syscalls:sys_enter_connect / sys_enter_bind | NETWORK | 10% | kb_network.bpf.c
Memory map/protect | tracepoint:syscalls:sys_enter_mmap / sys_enter_mprotect | MEMORY | 15% | kb_memory.bpf.c


<p>All six are also combined into a single unified object, <code>kbd_sensor.bpf.c</code>, which is the actual production sensor — the individual per-hook binaries above remain useful for isolated testing/debugging (see [[kb-core]]).</p>
<h3>Privilege escalation detection</h3>
<p><code>commit_creds</code> is hooked to snapshot <code>uid</code>/<code>gid</code>/<code>euid</code>/<code>cap_effective</code> per-pid and diff against the previous snapshot on every call. An event is only emitted when credentials actually changed; <code>escalation</code> is flagged when <code>new_uid &lt; old_uid</code> or <code>new_euid == 0</code>.</p>
<h3>Memory anomaly detection</h3>
<p><code>kb_memory.bpf.c</code> flags:</p>
<ul>
<li><strong>RWX mappings</strong> (<code>PROT_READ | PROT_WRITE | PROT_EXEC</code> all set) — classic shellcode staging.</li>
<li><strong>Anonymous + executable mappings.</strong></li>
<li><strong>W^X violations</strong> on <code>mprotect</code> — adding <code>PROT_EXEC</code> to an existing mapping (write-then-execute is a canonical exploit pattern).</li>
</ul>
<h3>Sensitive file surveillance</h3>
<p>Currently checks path prefixes for <code>/etc/shadow</code>, <code>/etc/passwd</code>, <code>/etc/sudoers</code>, <code>/root/</code>, and (standalone collector only) <code>/.ssh/</code>. See [[Event Contract]] for the exact behavior difference between the standalone collector and the unified sensor.</p>
<h2>Proposed Additional Hooks (not yet implemented)</h2>
<p>The following were identified as high-value gaps in <code>docs/architecture/hookpoints.md</code> and are tracked as future work, not current behavior:</p>
<p><strong>Process &amp; Execution</strong></p>
<ul>
<li><code>kprobe:do_execveat_common</code> — catches <code>execveat()</code> (exec from file descriptor), a common LOLBin evasion vector</li>
<li><code>tracepoint:sched:sched_process_ptrace</code> — ptrace attachment detection (debugger/injection)</li>
<li><code>kprobe:kernel_clone</code> — lower-level than sched tracepoints; catches flags like <code>CLONE_NEWUSER</code></li>
</ul>
<p><strong>Privilege &amp; Credential</strong></p>
<ul>
<li><code>kprobe:security_capable</code> — fires on every capability <em>check</em>, not just changes</li>
<li><code>kprobe:set_user</code> — UID transitions bypassing <code>commit_creds</code> in some paths</li>
<li><code>kprobe:override_creds</code> / <code>kprobe:revert_creds</code> — abusable for temporary escalation</li>
</ul>
<p><strong>Memory &amp; Code Injection</strong></p>
<ul>
<li><code>kprobe:__do_mmap</code> — finer-grained anonymous+exec detection</li>
<li><code>uprobe</code> on <code>libc:dlopen</code> — dynamic library injection into running processes</li>
<li><code>kprobe:process_vm_writev</code> — direct cross-process memory write (near-exclusively used for injection)</li>
</ul>
<p><strong>File &amp; Filesystem</strong></p>
<ul>
<li><code>kprobe:vfs_write</code> on <code>/proc/*/mem</code> — writing to another process's memory via procfs</li>
<li><code>lsm:inode_rename</code> — file rename tricks (log tampering, binary swapping)</li>
<li><code>kprobe:security_inode_create</code> — file creation in sensitive directories (<code>/etc</code>, <code>/bin</code>, <code>/lib</code>)</li>
<li><code>lsm:file_open</code> on <code>/etc/passwd</code>, <code>/etc/sudoers</code>, <code>/root/.ssh/</code> — targeted credential surveillance</li>
</ul>
<p><strong>Network</strong></p>
<ul>
<li><code>kprobe:tcp_connect</code> — full socket struct including dest IP/port before syscall return</li>
<li><code>kprobe:udp_sendmsg</code> — DNS exfiltration / C2-over-UDP that <code>tracepoint:net</code> may miss</li>
<li><code>lsm:socket_bind</code> on privileged ports — listener setup by a non-privileged process post-escalation</li>
</ul>
<p><strong>Kernel Integrity</strong></p>
<ul>
<li><code>kprobe:kallsyms_lookup_name</code> — rootkit symbol-resolution technique</li>
<li><code>kprobe:ftrace_set_filter</code> — tampering with KB's own tracing subsystem</li>
<li><code>kprobe:module_put</code> / <code>kprobe:try_module_get</code> — LKM reference-count monitoring</li>
</ul>
<p><strong>Timers &amp; Scheduling (Persistence Detection)</strong></p>
<ul>
<li><code>kprobe:mod_timer</code> — unusual timer registration (persistence callbacks)</li>
<li><code>tracepoint:irq:softirq_entry</code> on unusual vectors — deferred-execution tricks</li>
</ul>
<blockquote>
<p><strong>Highest-value gaps flagged in the docs:</strong> <code>process_vm_writev</code>, <code>security_capable</code>, <code>do_execveat_common</code>, and the <code>/proc/*/mem</code> write hook — these cover injection and privilege-probing patterns the current hook set leaves partially blind to.</p>
</blockquote>
<p>See also: [[Cross Kernel Portability]] for how new hooks should be written to remain CO-RE compatible, and [[kb-core]] for the build system.</p></body></html>