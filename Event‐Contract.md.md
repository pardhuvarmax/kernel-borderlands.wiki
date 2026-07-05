<html><head></head><body><h1>Event Contract — kb-core ↔ kb-control-plane</h1>
<p>This is the <strong>locked</strong> set of <code>event_type</code> values and metadata key conventions produced by the unified eBPF sensor (<code>kbd_sensor.bpf.c</code>) and consumed downstream. Treat changes to this contract as breaking — coordinate across <code>kb-core</code> and <code>kb-control-plane</code> before modifying.</p>
<h2><code>event_type</code> values (locked)</h2>
<pre><code>process_exec, process_exit, syscall, privilege_change,
file_access, network_connect, network_bind,
memory_mmap, memory_mprotect
</code></pre>
<p>Internally these map to the unified event constants:</p>

Constant | Value | event_type
-- | -- | --
KB_EVT_PROCESS_EXEC | 0 | process_exec
KB_EVT_PROCESS_EXIT | 1 | process_exit
KB_EVT_SYSCALL | 2 | syscall
KB_EVT_PRIVILEGE_CHANGE | 3 | privilege_change
KB_EVT_FILE_ACCESS | 4 | file_access
KB_EVT_NETWORK_CONNECT | 5 | network_connect
KB_EVT_NETWORK_BIND | 6 | network_bind
KB_EVT_MEMORY_MMAP | 7 | memory_mmap
KB_EVT_MEMORY_MPROTECT | 8 | memory_mprotect


<h2>Notes on the current implementation</h2>
<ul>
<li>The unified sensor (<code>kbd_sensor.bpf.c</code>) suppresses <code>syscall</code>-type events from the per-event path entirely (<code>KB_EVT_SYSCALL</code> is skipped in <code>handle_event()</code>); syscall behavior is instead scored via the separate periodic entropy scan described in [[Zone Model And Scoring]].</li>
<li><code>kb-control-plane</code>'s <code>OnProcessState</code> populates a subset of these keys today (<code>zone</code>, <code>composite</code>, <code>dim_syscall</code>, <code>dim_privilege</code>) when fanning out <code>KBEvent</code>s to dashboard/AADS subscribers — full metadata population per event_type is an open item.</li>
<li><strong>Open question flagged in the docs:</strong> does the scoring engine route by <code>event_type</code> to apply weights itself, or does <code>kb-core</code> need to send a pre-computed <code>score_delta</code>? As of the current build, <code>kb-core</code>'s native <code>kb_scoring.c</code> computes the composite/EMA/zone and sends the <em>result</em> over the wire (see [[Wire Protocol]]) — <code>kb-control-plane</code> does not recompute scores, it consumes them.</li>
</ul>
<h2>Sensitive Path List (<code>file_access</code>)</h2>
<p>The current sensitivity check (both the standalone <code>kb_file.bpf.c</code> collector and the unified sensor) flags:</p>
<ul>
<li><code>/etc/shadow</code></li>
<li><code>/etc/passwd</code></li>
<li><code>/etc/sudoers</code></li>
<li><code>/root/</code></li>
<li><code>/.ssh/</code> <em>(standalone collector only — not yet ported to the unified sensor's <code>is_sensitive_path()</code>)</em></li>
</ul>
<p>See <code>docs/architecture/hookpoints.md</code> (→ [[Kernel Hook Points]]) for a larger list of proposed sensitive-file and credential-surveillance hooks not yet implemented.</p>
<p>See also: [[Wire Protocol]], [[Kernel Hook Points]], [[kb-core]].</p></body></html>