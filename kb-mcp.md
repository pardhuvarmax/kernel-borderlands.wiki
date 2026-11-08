# kb-mcp: Model Context Protocol server

**Language:** Go · `kb-op/kb-mcp/`. A Model Context Protocol server speaking **JSON-RPC 2.0 over stdio** so an AI assistant can read KB's state.

## What it exposes today

One **read-only** tool:

| Tool | Returns |
|---|---|
| `kb.get_statistics` | global telemetry statistics (as from `GetSystemStats`) |

It **cannot contain anything.** Earlier docs list `kb.get_process`, `kb.list_anomalies` and `kb.quarantine_process`; those are design intent, not shipped. Keeping the surface read-only is deliberate while the agent-trust story matures ([Security Model](Security-Model)).

## Build and run

```bash
cd kb-op/kb-mcp
go build -o kb-mcp main.go
./kb-mcp                       # JSON-RPC over stdio; configure it as an MCP server in your client
```

It needs access to `kba.sock` (group `kb`).

## Extending it

Add tools in `main.go`'s tool list and handler. Any tool that mutates state must go through the same gated RPCs as every other client (`SetContainment`, `SubmitAgentDecision`), never around them, and needs an ADR first.

## Related

[Operator Interfaces](Operator-Interfaces) · [API Reference](API-Reference)
