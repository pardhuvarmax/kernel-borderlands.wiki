# Storage and Audit

`kbd` keeps process state in a **two-tier store** and records every consequential decision in a **tamper-evident, hash-chained audit log**. Design record: [`docs/development/adr/ADR-1.md`](https://github.com/pardhuvarmax/kernel-borderlands/blob/main/docs/development/adr/ADR-1.md). Code: `kb-control-plane/internal/store/`, `internal/audit/`.

## Two-tier store (ADR-1)

| Tier | Technology | Role | Properties |
|---|---|---|---|
| **L1 (hot path)** | pure-Go `sync.Map` | Authoritative for live enforcement decisions | about 30 to 50 ns access, no CGO, **no disk I/O on the ingestion path** |
| **L2 (cold path)** | embedded SQLite, WAL mode (`journal_mode=WAL`, `synchronous=NORMAL`) | Durability, audit, operator queries, cold-start recovery | single writer (`SetMaxOpenConns(1)`), asynchronous write-behind through a buffered channel and a background flush worker |

**Rule: no enforcement decision may synchronously depend on disk I/O.** Reads that back enforcement (`VerifyStartTime`, `GetProcessState`, `ListZone`) are served from L1 only.

### Cold start

On every start, `Store.Restore()` sweeps L2 to rebuild L1 *before* the ingestion hook goes live. This closes the "volatile memory risk" in ADR-1 (a fresh L1 would otherwise miss `VerifyStartTime` for every already-tracked PID). A cold-start scrape of `/proc` also seeds state at boot.

### Shutdown ordering

A background goroutine draining the L2 queue must be **fully drained and terminated before the database connection closes**. `Close()` closes the pipe channel, waits on the `l2Done` barrier, and only then closes SQLite. (Skipping this produced `sql: database is closed` races.)

### Process lifecycle

The sensor sends a `process_exit` frame (wire msg 4). It triggers immediate L1/L2 eviction, closing a PID-reuse gap. Records are keyed by `(pid, start_time_ns)`.

### Tables (from the specification)

| Table | Purpose |
|---|---|
| `process_state` | one row per `(pid, start_time_ns)`: ppid, uid, comm, zone, accumulated flags, event count, composite score, last update |
| `zone_transitions` | every zone change with from/to zone, EMA score, timestamp |
| `audit_log` | the hash chain below |

### What was rejected, and why

| Rejected | Reason |
|---|---|
| Kafka / Docker-based transport | virtualisation, JVM memory overhead and loopback constraints are unacceptable on an endpoint tool's ingestion hot path |
| RocksDB / LevelDB | single-process locking, compaction stalls, no relational queries |
| PostgreSQL | nothing in the repository uses it; SQLite holds both process state and audit |

## Audit log

Every containment, policy and operator action is appended with an actor and a reason. Each row's hash covers its fields **and the previous row's hash**:

```
entry_hash = SHA-256( ts | action | subject | actor | reason | prev_hash )
```

Mutating or deleting any row therefore breaks every hash after it.

> The specification's code snippet shows a simplified four-field form (`ts|action|subject|lastHash`) and columns `prev_hash`/`curr_hash`. The implementation in `internal/audit/audit.go` also covers `actor` and `reason` and stores `entry_hash`. Treat the code as authoritative for the exact column names, and `docs/specifications/` as the intent.

### Verifying and exporting

```bash
kbctl audit verify         # walks the chain, reports the first broken link
kbctl audit export         # full log as JSON
```

The same operations exist as gRPC calls (`VerifyAuditChain`, `ExportAuditLog`) and `GET /api/audit/verify` ([API Reference](API-Reference)). The verification gap flagged in the control-plane catalog (a chain that was implemented but never callable) is closed.

### Typical audit actions

| Action | When |
|---|---|
| containment applied / released | operator, policy or agent action |
| `CONTAINMENT_REFUSED_BY_SENSOR` | the sensor's CPM/CWP gate refused (non-`APPLIED` ack) |
| `OBSERVE_ONLY_WOULD_<ACTION>` | `KB_OBSERVE_ONLY=1` suppressed an automatic action |
| `ALLOWLIST_EXEMPT_*` | the allowlist exempted a process from automatic containment |
| SSH session start/end | recorded by the operator-console wrapper (`RecordSSHSession`) |

### Limits worth knowing

- **Tamper-*evident*, not tamper-*proof*.** An attacker with write access to the database can rewrite the whole chain consistently; the chain proves *consistency*, and an off-host anchor (exporting hashes) is needed for stronger guarantees.
- Agent-supplied identity fields are advisory (see [Security Model](Security-Model)).

## Related

[kb-control-plane](kb-control-plane) · [Containment Model](Containment-Model) · [Security Model](Security-Model) · [API Reference](API-Reference)
