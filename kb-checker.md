<html><head></head><body><h1>kb-checker — Safety &amp; Integrity Enforcement Layer</h1>
<p><strong>Language:</strong> Rust · <strong>Primary Maintainer:</strong> Pardhu Varma — Systems &amp; Security (Rust) · <strong>Collaborator:</strong> Tejaswini — Defensive Security</p>
<p>Rust-based safety and integrity enforcement layer for Kernel Borderlands. Operates independently of the behavioral analytics pipeline to continuously verify the integrity and health of critical KB components. It validates the runtime state of eBPF programs, monitors the Control Plane, AADS subsystem, and native services, quarantines or isolates compromised components when necessary, and generates alerts for administrative review. Its purpose is to ensure that the Kernel Borderlands infrastructure itself remains trusted, resilient, and operational.</p>
<h2>Three Enforcement Protocol Layers</h2>
<ol>
<li><strong>Program State Verification</strong> — validates eBPF active program configurations and bytecodes in kernel memory.</li>
<li><strong>Control Plane Audits</strong> — continuously checks Go UDS sockets and process health.</li>
<li><strong>Swarm Verification</strong> — verifies Ray container execution states and consensus messaging health.</li>
</ol>
<h2>Structure</h2>
<pre><code>kb-checker/
├── src/
│   ├── main.rs             CLI entry point
│   ├── lib.rs              Library exports
│   ├── integrity/          eBPF and runtime component integrity validation
│   ├── service_check/      KB service health checker
│   ├── report/             Safety alerts and status report generation
│   └── grpc/               Optional gRPC server mode
├── event_sets/             JSON threat simulation scenarios
└── tests/
</code></pre>
<h2>Threat Simulation Event Sets (<code>event_sets/</code>)</h2>
<p>JSON threat models used by the integrity validator to test rules and behavior pipelines under controlled simulation profiles.</p>

Set | Purpose
-- | --
privilege_escalation.json | setuid/setcap sequences
reverse_shell.json | socket → connect → dup2 → execve
lateral_movement.json | network scanning + SSH
credential_access.json | /etc/shadow access
memory_exploit.json | mmap/mprotect RWX patterns
normal_nginx.json | Benign nginx traffic (should NOT trigger)
normal_postgres.json | Benign postgres traffic (should NOT trigger)

<p>Format:</p>
<pre><code class="language-json">{
  "name": "reverse_shell",
  "should_trigger": true,
  "description": "Classic reverse shell pattern",
  "events": [
    {"type": "exec", "pid": 1234, "comm": "bash", "ppid": 999},
    {"type": "network", "pid": 1234, "dst": "192.168.1.100", "port": 4444}
  ]
}
</code></pre>
<h2>Build &amp; Run</h2>
<pre><code class="language-bash">cd kb-checker
cargo build --release
./target/release/kb-checker monitor --all
</code></pre>
<h2>Tests</h2>
<pre><code class="language-bash">cargo test
</code></pre>
<p>See also: [[kb-control-plane]], [[kb-aads]], [[Architecture]].</p></body></html>