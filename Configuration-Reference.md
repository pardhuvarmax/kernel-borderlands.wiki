# Configuration Reference

Everything an operator can set: files, daemon flags, environment variables and what is actually read at runtime. Source: `config/README.md`, `kb-control-plane/cmd/kbd/main.go`, `packaging/systemd/*.service`.

## What is really read at runtime

| File | Consumer | Installed to | Status |
|---|---|---|---|
| `policy.yaml` | `kbd --policy` | `/etc/kb/policy.yaml` | **used** |
| `rules.yaml` | `kbd --rules` → compiled and pushed to the sensor | `/etc/kb/rules.yaml` | **used** |
| `workloads.yaml` | `kbd --workloads` (CWP) | `/etc/kb/workloads.yaml` | **used** (empty by default) |
| `allowlist.yaml` | `kbd --allowlist` | `/etc/kb/allowlist.yaml` | **used** |
| `agents.yaml` | `kbagents` | `/etc/kb/agents.yaml` | **used** by the swarm |
| `kb.yaml` | none | n/a | **design intent only**; no binary reads it |
| `dashboard.yaml` | none | n/a | no consumer in shipped binaries |

> Runtime files live in `kb-control-plane/config/`; `config/` at the repository root holds examples and the swarm/dashboard files. Copy `*.yaml.example` to `*.yaml` and edit. Never commit secrets there.

## `policy.yaml`

```yaml
defaults:
  suspicious:  40.0          # advisory score bands (do NOT drive zones; see Zone Model)
  borderlands: 75.0

sensitive_paths: []          # ADDITIVE ONLY to the compiled-in floor; absolute, <= 63 bytes, not "/"
                             # takes effect on sensor (re)connect, not live

known_destinations: []       # IPv4 or CIDR the operator vouches for (e.g. an offsite backup host)
  # - 10.20.0.5
  # - 192.168.50.0/24

policies:
  - comm: nginx
    suspicious: 55.0
    borderlands: 85.0
    allow_network: true
    auto_terminate: false
  - comm: postgres
    auto_terminate: false    # TERMINATE really kills since 1.1.0; opt in per deployment
  - comm: bash
    auto_terminate: false
    # auto_namespace_on_exfil_beacon: false   # opt-in automatic NAMESPACE on a beacon hit
```

| Field | Effect |
|---|---|
| `defaults.suspicious` / `borderlands` | defaults for advisory bands (40 / 75) |
| `sensitive_paths` | extra tracked credential paths. Validated and pushed to the sensor at connect time; the compiled-in floor can never be narrowed |
| `known_destinations` | makes `dest_known` = 1 for a process whose last connection went there. **An input feature only; it never suppresses containment.** A bad entry rejects the *whole* list; prefixes shorter than `/8` are refused. Applied by `kbctl policy reload` |
| `policies[].comm` | process name the entry applies to |
| `policies[].auto_terminate` | **the only automatic route to TERMINATE.** Off by default |
| `policies[].auto_namespace_on_exfil_beacon` | opt in to automatic NAMESPACE containment on a beacon hit; off by default (statistical heuristic, real false-positive risk) |
| `policies[].suspicious`, `borderlands`, `allow_network` | parsed; per-name thresholds are not consumed by `kbd` today (the actions above are) |

Apply changes without a restart: `kbctl policy reload`.

## `rules.yaml`

The behaviour-engine rule set ([Behavior Engine](Behavior-Engine)). Each rule:

```yaml
- name: reverse_shell_compromised
  description: "Outbound connection followed by shell execution"
  required_flags: [KB_EV_OUTBOUND_CONNECT, KB_EV_SPAWNED_SHELL]
  optional_flags: []          # with optional_min: N, at least N of these
  sequence: [KB_SEQ_OUTBOUND_CONNECT, KB_SEQ_EXEC_SHELL]
  window_seconds: 60
  target_state: KB_STATE_COMPROMISED
  reason: KB_REASON_REVERSE_SHELL_CHAIN
  min_source_state: KB_STATE_BORDERLANDS
```

`kbd --rules ""` disables the push and the sensor uses its compiled-in defaults. Rules are sent on connect, **before** sensitive paths.

## `allowlist.yaml`

Names exempt from **automatic** containment (not from scoring, zone changes or audit). An entry is honoured only when **all** hold:

1. the process's real executable (`/proc/<pid>/exe`) is under a trusted system directory (`/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, `/usr/lib/systemd`, `/lib/systemd`, `/usr/libexec`);
2. that executable *is* the named binary: basename equals the `comm` (compared at the 15-byte limit) or, if `path:` is set, equals that exact path. A process can rename its `comm`, so `/usr/bin/python3` calling itself "sshd" is not exempt;
3. the file is root-owned and not group or world writable;
4. the process is still running (an exited process fails closed).

Keep it short: names such as `cat`, `tar` or `python` cannot be listed safely; tune `policy.yaml` for those. Re-read on `kbctl policy reload`. Exempt events are audited as `ALLOWLIST_EXEMPT_*`.

## `workloads.yaml`

CWP registry, see [CPM and CWP](CPM-And-CWP). Reload live with `kbctl workload reload`; optional signing with `--workloads-pubkey`.

## `agents.yaml`

```yaml
ray:
  mode: local              # local = in-process single node; cluster = ray.init(address="auto")
swarm:
  patroller: 2
  hunter: 2
  healer: 1
  containment: 1
  signal_relay: 1
jury:
  pool_size: 5             # a fresh Jury is spawned per consensus round
patroller:
  suspicious_threshold: 40.0   # separate from kbd's policy.yaml on purpose
```

One Judge and one Executor are long-lived; Jury members and Containment militia squads are spawned dynamically, not configured here. Keys must match `AgentRole` values (singular).

## `kbd` command-line flags

| Flag | Default | Meaning |
|---|---|---|
| `-d`, `--db` | `/var/lib/kbd/state.db` | SQLite state database |
| `-p`, `--policy` | `config/policy.yaml` | policy file |
| `--rules` | `config/rules.yaml` | rules file; empty disables the push |
| `--workloads` | `config/workloads.yaml` | CWP registry |
| `--allowlist` | `config/allowlist.yaml` | allowlist |
| `--workloads-pubkey` | none | Ed25519 public key; when set, `workloads.yaml` **must** be validly signed |
| `--http-addr` | `127.0.0.1:8080` (or `KB_HTTP_BIND`) | HTTP/SSE bind |
| `--grpc-socket` | from `KB_GRPC_SOCKET` | gRPC UDS path |

The packaged unit runs: `kbd --db /var/lib/kbd/state.db --policy /etc/kb/policy.yaml --rules /etc/kb/rules.yaml --workloads /etc/kb/workloads.yaml --allowlist /etc/kb/allowlist.yaml`.

## Environment variables

### `kbd`

| Variable | Default | Effect |
|---|---|---|
| `KB_OBSERVE_ONLY` | unset | `1` turns automatic containment into `OBSERVE_ONLY_WOULD_*` audit entries ([Runbook](Operations-Runbook#observe-only-mode)) |
| `KB_HTTP_API_TOKEN` | unset | Bearer token for mutating HTTP routes; unset means they return 503 |
| `KB_HTTP_BIND` | `127.0.0.1:8080` | HTTP bind address |
| `KB_HTTP_CORS_ORIGIN` | `http://localhost:5173,http://127.0.0.1:5173` | allowed CORS origins (comma separated) |
| `KB_SOCKET_PATH` | `/run/kb/kbd.sock` | telemetry socket |
| `KB_CONTROL_SOCKET_PATH` | `/run/kb/kbct.sock` | control socket |
| `KB_GRPC_SOCKET` | `/run/kb/kba.sock` | gRPC socket |
| `KB_CHECKER_SOCKET` | `/run/kb/kbc.sock` | checker diagnostics |
| `KB_AADS_API_ADDR` | `http://127.0.0.1:8601` | AADS status API |
| `KB_AGENT_ALLOWLIST` | `patroller,hunter,healer,containment,judge,jury,executor` | accepted `authorized_by` identities |
| `KB_AGENT_MIN_INTERVAL_MS` | `200` | per-agent decision throttle |
| `KB_PROTECTED_COMM` | `systemd,kbd,kbd_sensor,init` | commands `kbd`'s enforcer refuses to contain |

### `kbd_sensor`

| Variable | Default | Effect |
|---|---|---|
| `KB_BYTES_SENT` | off | `1` loads the `security_socket_sendmsg` byte counter (feature `bytes_sent_kib`) |
| `KB_SENSOR_EXIT_STATE` | `anomalous` | what final state to publish at process exit: `anomalous`, `all` (lab captures), `off`. Always rate-limited (2000/s) |
| `KB_TLS_GO_UPROBE` | on | `0` disables Go `crypto/tls` uprobes |
| `KB_SENSOR_VERBOSE` | off | `1` verbose event logging |
| `KB_USE_PERFBUF` | `0` | **build-time** (`make KB_USE_PERFBUF=1`): perf-buffer transport for older kernels |

Set per-unit overrides with `sudo systemctl edit kbd` (a `[Service] Environment=` drop-in) and **remove capture-only overrides afterwards**.

## Files under `/etc/kb/` and elsewhere

| Path | Purpose |
|---|---|
| `/etc/kb/api.env` | `KB_HTTP_API_TOKEN=…` (`root:kb`, `0640`), loaded by `kbd.service` |
| `/etc/kb/authorized_keys` | operator SSH public keys (`kbctl ssh add-key`) |
| `/etc/kb/sshd_kb-operator.conf` | the operator `sshd` instance config |
| `/etc/kb/ebpf_policies.json` | expected bytecode signatures for `kb-checker` |
| `/etc/kb/checker.enabled` | **must stay absent** while `kb-checker` is held down |
| `/var/lib/kbd/state.db` | SQLite L2 store and audit log |
| `/run/kb/` | sockets (tmpfs) |

## Related

[Operations Runbook](Operations-Runbook) · [Containment Model](Containment-Model) · [kbctl Reference](kbctl-Reference) · [Exfiltration and Beacon Detection](Exfiltration-And-Beacon-Detection)
