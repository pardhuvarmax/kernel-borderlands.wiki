<html><head></head><body><h1>kb-control-plane — <code>kbd</code> Daemon</h1>
<p><strong>Language:</strong> Go · <strong>Primary Maintainer:</strong> Tejaswini — Defensive Security, Control &amp; Communication Pipelines · <strong>Collaborator:</strong> Pardhu Varma — Security &amp; gRPC Support</p>
<p>The privileged userland daemon mediating between the eBPF observation layer and all higher-level components. Implements the two-tier storage architecture described in <code>docs/shared-docs/ADR/ADR-1.md</code>.</p>
<h2>Structure</h2>
<pre><code>kb-control-plane/
├── cmd/kbd/                 Daemon entry point (Cobra CLI)
├── internal/
│   ├── controlplane/         Core orchestration + all 6 gRPC handlers
│   ├── ipc/                   UDS listener + wire protocol parser
│   ├── store/                 L1 (in-memory) / L2 (SQLite WAL) hybrid store
│   ├── policy/                YAML-defined policy engine
│   ├── enforcement/            Containment primitives
│   └── audit/                  SHA-256 hash-chained audit log
├── proto/                    gRPC service definitions (kb.proto)
├── config/                   kb.yaml, policy.yaml, allowlist.yaml
└── tests/
</code></pre>
<h2>Two-Tier Storage (ADR-1)</h2>
<ul>
<li><strong>L1 (hot path):</strong> <code>sync.Map</code>, pure Go, lock-free — authoritative for live enforcement decisions. ~30–50ns access. No CGO, no disk I/O on the ingestion path.</li>
<li><strong>L2 (cold path):</strong> embedded SQLite compiled into the binary, WAL mode (<code>journal_mode=WAL</code>, <code>synchronous=NORMAL</code>) — durable persistence, audit trail, operator queries, and cold-start recovery. Single-writer (<code>SetMaxOpenConns(1)</code>), async write-behind via a buffered channel + background flush worker.</li>
</ul>
<p><strong>Rule: no enforcement decision may synchronously depend on disk I/O.</strong> Reads that back enforcement (<code>VerifyStartTime</code>, <code>GetProcessState</code>, <code>ListZone</code>) are served from L1 only.</p>
<p>On every daemon start, <code>Store.Restore()</code> sweeps L2 to rebuild L1 <em>before</em> the eBPF ingestion hook goes live — mitigating the "Volatile Memory Risk" called out in ADR-1 (a fresh L1 would otherwise miss <code>VerifyStartTime</code> for every already-tracked PID until a new <code>ProcessState</code> message arrived).</p>
<p>Kafka/Docker-based transport was considered and explicitly <strong>rejected</strong>: virtualization layers, JVM memory overhead, and network loopback constraints were judged unacceptable for an endpoint security tool's ingestion hot path. RocksDB/LevelDB were also rejected (single-process locking, compaction stalls, no relational query support).</p>
<h2><code>internal/ipc</code> — Transport</h2>
<p>Unix Domain Socket listener + the [[Wire Protocol]] parser (<code>wire.go</code>, <code>listener.go</code>, <code>wire_test.go</code>). Transport-only: no behavioral analysis, policy evaluation, enforcement, or AI inference happens here.</p>
<h2><code>internal/store</code> — Process Store</h2>
<p>In-memory + SQLite-backed behavioral state store. Canonical runtime state shared across the Control Plane and consumed by Policy, Audit, and AADS.</p>
<pre><code>process.go      // Process state management (upsert, verify, list, restore)
schema.go       // Store struct + SQLite schema (process_state, zone_transitions, audit_log)
store_test.go   // Store tests
</code></pre>
<h2><code>internal/policy</code> — Policy Engine</h2>
<p>Loads <code>policy.yaml</code>, exposes <code>AutoTerminate(comm)</code> to the control plane. Per-comm <code>suspicious</code>/<code>borderlands</code> thresholds are parsed (<code>defSus</code>/<code>defBor</code> defaults: 40/75) but — as of the current build — not yet consumed anywhere on the Go side; zone classification happens natively in <code>kb-core</code>'s <code>kb_scoring.c</code> and arrives pre-computed. See [[Zone Model And Scoring]] for the full policy schema.</p>
<h2><code>internal/enforcement</code> — Containment</h2>
<p>Applies graduated containment based on zone classification:</p>

Level | Mechanism | Status
-- | -- | --
CGROUP | cgroup v2 CPU throttle | Implemented
SECCOMP | libseccomp network block | TODO
NAMESPACE | mnt/net/user namespace isolation | TODO
TERMINATE | SIGKILL | Implemented


<p><code>SubmitAgentDecision</code> enforces a minimum-confidence gate (currently <code>0.85</code>) for <code>TERMINATE</code> actions submitted by AADS agents — the AI Dependency Constraint referenced in project docs (Sec 7.1 of the design doc): agent recommendations alone can never authorize the most destructive action.</p>
<h2>Setup &amp; Run</h2>
<pre><code class="language-bash">cd kb-control-plane
go get google.golang.org/grpc      # first time only
make proto                          # requires protoc + protoc-gen-go + protoc-gen-go-grpc
go mod tidy
make run                            # or: go run ./cmd/kbd
# or with a non-default config:
go run ./cmd/kbd --config path/to/kb.yaml
</code></pre>
<h2>Tests</h2>
<pre><code class="language-bash">go test ./...
</code></pre>
<p>Coverage: scoring engine unit tests (EMA, weights, zones), enforcement logic, gRPC integration, and audit chain verification. <code>controlplane_test.go</code> specifically pins the PID-reuse guard behavior (<code>VerifyStartTime</code>) — stale transitions must not trigger enforcement or an audit entry, while unknown PIDs "fail open" by design (documented, not accidental).</p>
<p>See also: [[Wire Protocol]], [[Zone Model And Scoring]], [[Architecture]].</p></body></html>