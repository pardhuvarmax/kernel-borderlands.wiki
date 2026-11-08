# kb-dashboard: web console

**Stack:** React 19, TypeScript, Vite, Recharts · `kb-op/kb-dashboard/`. Talks to `kbd` over REST and **Server-Sent Events** (`/api/events`), **not WebSockets**, and there is **no D3 force graph** (neither is a dependency of this package; older docs said otherwise).

## Views

The sidebar groups (from `src/App.tsx`):

| Group | Views |
|---|---|
| Core Monitoring | Processes, Zone Topology, Alerts, Telemetry |
| Platform Management | Services, Containment, Consensus Log, Rogue Management |
| System | Console, Settings |

Content includes process tables with zone and score, threat-level distribution charts, a live alert feed, agent/swarm status, metrics, policy view and logs, and **isolate / kill / restore** actions.

## How it is served

| Mode | Where | Notes |
|---|---|---|
| Packaged | `kbopd.service` on `127.0.0.1:8082` | the unified `kbopd`/`kb-tui` binary embeds the built dashboard; `kbctl dashboard open` |
| Development | Vite on `:5173` | `npm run dev`; `kbd` allows this CORS origin by default |

Mutating buttons call `/api/isolate`, `/api/kill`, `/api/restore` and need the API token. The packages generate it into `/etc/kb/api.env`; `kbctl dashboard open` passes it to the browser as a URL fragment (never sent to a server). Without a token those routes return 503 by design ([API Reference](API-Reference#authentication-and-cors)).

## Build

```bash
cd kb-op/kb-dashboard
npm install
npm run dev          # development
npm run build        # production assets
```

Node 20+.

## Related

[Operator Interfaces](Operator-Interfaces) · [API Reference](API-Reference)
