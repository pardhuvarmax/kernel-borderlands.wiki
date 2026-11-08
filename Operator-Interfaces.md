# Operator Interfaces (`kb-op/`)

Four independent surfaces for watching and steering KB. Enforcement never depends on any of them being up. Overview doc: `kb-op/README.md`; spec: `docs/specifications/operator_interfaces_spec.md`. Primary owner: Rupa (with Pardhu on the TUI architecture and Tejaswini on operator auth and SSH).

| Surface | Language | Reaches `kbd` via | Best for | Page |
|---|---|---|---|---|
| **kbctl** | Go (Cobra) | gRPC `kba.sock` | scripts, stack lifecycle, audit | [kbctl Reference](kbctl-Reference) |
| **kb-tui** | Rust (ratatui, tonic) | gRPC `kba.sock`, served over SSH | headless servers, remote operators | [kb-tui](kb-tui) |
| **kb-dashboard** | React 19 + TypeScript | HTTP + SSE on loopback | browser monitoring | [kb-dashboard](kb-dashboard) |
| **kb-mcp** | Go | gRPC, JSON-RPC 2.0 on stdio | AI assistants (read-only) | [kb-mcp](kb-mcp) |

```mermaid
flowchart TD
    subgraph kbd["kbd (control plane)"]
      G["gRPC kba.sock"]
      H["HTTP + SSE 127.0.0.1:8080"]
    end
    CLI["kbctl"] --> G
    TUI["kb-tui"] --> G
    MCP["kb-mcp (stdio)"] --> G
    DASH["dashboard (kbopd, 127.0.0.1:8082)"] --> H
    SSHD["sshd@kb-operator :2222 (ForceCommand)"] --> TUI
```

## Access paths

| Goal | Command |
|---|---|
| Bring up everything | `sudo kbctl up` |
| Local web dashboard | `kbctl dashboard open` (served by `kbopd` on `127.0.0.1:8082`; the unified binary embeds the built dashboard) |
| Terminal console locally | `kbctl tui` or `cd kb-op/kb-tui && cargo run` |
| Terminal console remotely | add a key (`sudo kbctl ssh add-key key.pub`), then `ssh -p 2222 operator@host` or `kbctl ssh connect [host]` |
| Development dashboard | `cd kb-op/kb-dashboard && npm install && npm run dev` (port 5173; `kbd` allows that CORS origin by default) |

## Conventions

- **Theme:** neon orange `#FF5722` and toxic green `#00FF66`; zone colours SAFE / SUSPICIOUS / BORDERLANDS.
- **Mutating actions** (isolate, kill, restore, policy reload) are confirmed in the UI and recorded in the audit log. In the dashboard they need the API token.
- **Offline mode:** `kb-tui` starts in a clearly bannered demo mode if `kba.sock` is unreachable.
- Nothing listens beyond loopback except the operator SSH console.

## Related

[API Reference](API-Reference) · [Operations Runbook](Operations-Runbook) · [Security Model](Security-Model)
