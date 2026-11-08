# gRPC and HTTP API

`kbd` exposes two operator-facing APIs: a **gRPC service on a Unix socket** (the primary, full-fidelity interface) and a **loopback HTTP/SSE API** (for the dashboard). Definitions: `kb-control-plane/proto/kb.proto`, `internal/controlplane/{grpc,http}.go`.

## gRPC: `KernelBorderlands` on `/run/kb/kba.sock`

Unix socket, mode `0660`, owner `root`, group `kb` (the service sets the group after bind). **No TCP listener exists**; remote use goes through the operator SSH console. 13 calls:

| RPC | Request → Response | Purpose |
|---|---|---|
| `GetProcessState` | `PidRequest` → `ProcessState` | one process's tracked state |
| `ListZone` | `ZoneRequest` → stream `ProcessState` | processes currently in a zone |
| `SetContainment` | `ContainmentRequest` → `ContainmentResponse` | operator containment (pid, level, reason); audited |
| `StreamEvents` | `EventFilter` → stream `KBEvent` | `process_state` / `zone_transition` events ([Event Contract](Event-Contract)) |
| `StreamAlerts` | `EventFilter` → stream `Alert` | `BORDERLANDS_ENTRY`, `EXFIL_BEACON_SUSPECTED` |
| `SubmitAgentDecision` | `AgentDecision` → `DecisionAck` | **advisory** agent recommendation, heavily gated (below) |
| `GetSystemStats` | `Empty` → `SystemStats` | events/s, active processes |
| `VerifyAuditChain` | `Empty` → `AuditVerifyResponse` | `chain_intact`, `entries_verified`, `error` |
| `ExportAuditLog` | `Empty` → `AuditExportResponse` | all `AuditEntry` rows |
| `OverrideZone` | `ZoneOverrideRequest` → `ZoneOverrideResponse` | relabels the **L1 zone only**; does not touch kernel enforcement; audited; overwritten by the next real transition |
| `ReloadPolicy` | `Empty` → `ReloadPolicyResponse` | re-reads `policy.yaml`, replaces the engine, re-pushes sensitive paths over `kbct.sock` |
| `ReloadWorkloads` | `Empty` → `ReloadWorkloadsResponse` | re-reads `workloads.yaml`, broadcasts the CWP registry to every connected sensor; returns `workload_count` |
| `RecordSSHSession` | `SSHSessionEvent` → `Empty` | audit entry for an SSH console session; called by the wrapper script, not the TUI |

Also served: the standard gRPC health service.

### `SubmitAgentDecision` gates

An agent can never enforce on its own word. `kbd` applies, in order:

1. **Identity allowlist**: for destructive actions, `authorized_by` must contain a recognised agent identity. Default `patroller,hunter,healer,containment,judge,jury,executor` (`KB_AGENT_ALLOWLIST`, comma separated).
2. **Rate limit**: a minimum spacing **per agent ID**, default 200 ms (`KB_AGENT_MIN_INTERVAL_MS`). The same throttle covers `SetContainment`; a throttled call returns `ResourceExhausted`. The window advances on every attempt, not only accepted ones.
3. **Confidence**: a floor of **0.85** for `TERMINATE` (the "AI dependency constraint": agent recommendations alone cannot authorise the most destructive action).
4. **`kbd`'s own CPM and CWP gates**, then the sensor's, then the [acknowledged TERMINATE](Containment-Model#terminate-the-acknowledged-kill) protocol.

Identity fields remain advisory rather than cryptographic ([Security Model](Security-Model)).

### Message shapes

```
KBEvent  { pid, ppid, comm, event_type, score_delta, timestamp, metadata<string,string> }
Alert    { alert_id, alert_type, pid, comm, confidence, severity, timestamp, evidence[],
           protected_workload, owner_team, justification, policy_id }
AgentDecision { decision_id, agent_id, pid, action, confidence, authorized_by[] }
AuditEntry { ts_ns, action, subject, actor, reason, prev_hash, entry_hash }
```

## HTTP/SSE API (default `127.0.0.1:8080`)

Bound to loopback by default (`KB_HTTP_BIND`, `--http-addr`). Used by the dashboard.

| Route | Auth | Purpose |
|---|---|---|
| `GET /api/processes` | none | process list with zones and scores |
| `GET /api/alerts` | none | recent alerts |
| `GET /api/logs` | none | log/audit view |
| `GET /api/services` | none | service status page: sensor, checker, agents, DB and gRPC reachability |
| `GET /api/events` | none | **Server-Sent Events** live stream |
| `GET /api/metrics` | none | metrics for the dashboard |
| `GET /api/agents` | none | agent swarm status (proxied from the AADS status API, default `http://127.0.0.1:8601`, `KB_AADS_API_ADDR`) |
| `GET /api/policy` | none | current policy view |
| `GET /api/audit/verify` | none | runs the chain verification |
| `POST /api/isolate` | **Bearer token** | contain a process |
| `POST /api/kill` | **Bearer token** | terminate a process |
| `POST /api/restore` | **Bearer token** | release a process (sends level 0 so the kernel map entry is removed) |
| `POST /api/policy/reload` | **Bearer token** | reload `policy.yaml` |

Verbs for the mutating routes are shown as `POST`; confirm in `http.go` before scripting.

### Authentication and CORS

- Mutating routes require `Authorization: Bearer <KB_HTTP_API_TOKEN>`, compared in constant time.
- **No token configured means the routes are unusable** (HTTP 503 "API token not configured on server") rather than silently unauthenticated. This closed an early bug where they had no auth at all.
- Package installs generate the token into `/etc/kb/api.env` (`root:kb`, mode `0640`), loaded by `kbd.service`. `kbctl dashboard open` hands it to the browser as a URL **fragment**, so it is never sent to a server or logged.
- CORS allows the origins in `KB_HTTP_CORS_ORIGIN` (comma separated). Default for development: `http://localhost:5173` and `http://127.0.0.1:5173` (Vite). The packaged unit sets `http://127.0.0.1:8082,http://localhost:8082` (the `kbopd` dashboard).

## Choosing an interface

| Need | Use |
|---|---|
| Scripts and automation | `kbctl` ([kbctl Reference](kbctl-Reference)) or gRPC directly |
| Browser | the dashboard ([kb-dashboard](kb-dashboard)) over SSE |
| Remote shell access | the SSH console ([kb-tui](kb-tui)) |
| AI assistant | [kb-mcp](kb-mcp) (read-only) |
| Build a new client | generate stubs from `kb.proto`; Python stubs already exist in `kb-aads/comms/` |

## Related

[Event Contract](Event-Contract) · [Containment Model](Containment-Model) · [Configuration Reference](Configuration-Reference) · [Operator Interfaces](Operator-Interfaces)
