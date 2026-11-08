# Sockets and Boot Sequence

Every hop in KB is a named Unix domain socket or a loopback port, never a shared file. This page lists them all, who owns them, and the order in which the stack comes up. Canonical docs: `docs/architecture/boot_sequence_spec.md`, `packaging/README.md`, `docs/development/core-control/kba_uds_binding_spec.md`.

## Sockets (runtime directory `/run/kb/`, a tmpfs)

| Path | Owner · mode | Bound by | Used for |
|---|---|---|---|
| `/run/kb/kbd.sock` | `root` · `0660` | `kbd` | **telemetry**, sensor → `kbd` (one direction) |
| `/run/kb/kbct.sock` | `root` · `0660` | `kbd` | **control**, `kbd` → sensor: rules, sensitive paths, CWP registry, containment commands; the sensor's acks come back here |
| `/run/kb/kba.sock` | `root:kb` · `0660` | `kbd` | gRPC API for operators, AADS and `kb-checker`. The unit runs `chgrp kb` after bind so the `operator` account (group `kb`) can reach it |
| `/run/kb/kbc.sock` | `root` · `0660` | `kb-checker` | checker diagnostic gRPC (`kbd` is a client of it) |
| `/run/kb/kb-checker.pid` | `root` · `0600` | `kb-checker` | `flock` single-instance lock |

Override paths for development with `KB_SOCKET_PATH`, `KB_CONTROL_SOCKET_PATH`, `KB_GRPC_SOCKET`, `KB_CHECKER_SOCKET`.

### Loopback and network ports

| Endpoint | Service | Exposure |
|---|---|---|
| `127.0.0.1:8080` | `kbd` HTTP/SSE API | loopback (`KB_HTTP_BIND`) |
| `127.0.0.1:8082` | `kbopd`: embedded dashboard | loopback |
| `:2222` | `sshd@kb-operator`: operator SSH console | the only intended network service; key auth, `ForceCommand` to `kb-tui` |
| `127.0.0.1:8601` | AADS status API | loopback (`KB_AADS_API_ADDR`) |
| `localhost:8265` | Ray dashboard REST (the checker's swarm audit) | loopback |
| `:5173` | Vite dev server (development only) | dev machine |

**Invariant:** no TCP fallback anywhere, including local and distributed deployments. Redis was removed from the plan for the same reason.

## Why two sensor sockets

On the original single socket, a telemetry burst filled the send buffer; an ack or containment command written there could be delayed or lost, and a failed write used to tear the telemetry connection down. Splitting the directions means a flood can never starve containment.

## Boot order

```mermaid
sequenceDiagram
    participant Sd as systemd
    participant D as kbd.service
    participant S as kb-sensor.service
    participant Op as kbopd / sshd@kb-operator
    participant A as kbagents.service (optional)
    participant C as kb-checker.service (held down)
    Sd->>D: start
    D->>D: bind kbd.sock, kbct.sock, kba.sock
    D-->>Sd: sd_notify READY
    Sd->>S: start (Requires=kbd)
    S->>S: load and attach BPF, probe LSM
    S->>D: connect kbd.sock + kbct.sock
    D->>S: rules, sensitive paths, workloads
    Sd->>Op: start dashboard and SSH console
    Sd->>A: start swarm (if enabled)
    A->>D: register and stream over kba.sock
    Note over C: not started: held down by decision
```

1. **`kbd.service`** (`Type=notify`). Creates `/run/kb/` (`RuntimeDirectory=kb`), binds its three sockets, then signals readiness. Hardening: `NoNewPrivileges`, `PrivateTmp`, `ProtectHome`, `MemoryDenyWriteExecute`.
2. **`kb-sensor.service`** (`Requires=kbd.service`). `kbd_sensor` is an **independent OS process**; `kbd` never `exec`s it. It cannot start until `kbd` has bound its sockets because it connects as a client. The earlier spec had `kbd` itself loading eBPF; that was wrong and corrected.
3. **`kbopd.service`** (dashboard on 8082) and **`sshd@kb-operator.service`** (console on 2222) come up after `kbd`.
4. **`kbagents.service`** is installed as a launcher for the Python swarm and is **not enabled by default**.
5. **`kb-checker.service`** is **not started** in 1.1 (see below).

`kbctl up` does 1 to 4 in order and `kbctl down` reverses it ([kbctl Reference](kbctl-Reference)).

### Intended design with `kb-checker` (when enabled)

The spec describes a three-gate start-up: the checker runs a JIT bytecode signature audit against `/etc/kb/ebpf_policies.json`, a map integrity audit, and a liveness test (execute `/bin/true`, expect the event within 3 s), plus a hook latency check (under 500 ns). **If these fail it executes the Tampering Containment Protocol** (unload the sensor, report to `kbd`, exit 1) and, with `kbagents` ordered `Requires=kb-checker`, the swarm never starts. The timeline in the spec (kbd at about `T+4.5 s`, sensor `T+5.5 s`, checker `T+6 s` to `T+7.5 s`, swarm `T+8.5 s`) is an illustrative target, not a measured boot.

> **Operational status (decision of 2026-10-27).** `kb-checker` is under maintenance and **kept down**: `ConditionPathExists=/etc/kb/checker.enabled` in its unit, `kbctl up` skips it, `kbctl status` labels it "under maintenance and repairs", the packages never enable it, `scripts/migrate-legacy.sh` removes any boot autostart on every install and upgrade, and `kbagents` no longer `Requires=` it. A manual `systemctl start kb-checker` still works. **Do not create `/etc/kb/checker.enabled`** unless that decision is reversed. Why: its fail-closed protocol can kill the sensor and firewall the host over a missing dependency.

### Unit dependency lesson

`kb-checker` depends on `kb-sensor` with `Wants=`, **not** `Requires=`. A real boot test showed `Requires=` made the checker kill itself: its own recovery runs `systemctl stop/restart kb-sensor`, and `Requires=` stop-propagation then stopped the checker mid-response, which it misread as a fault.

## The SSH operator console

`kbd` hosts **no SSH server**. A second, independent OpenSSH instance (`sshd@kb-operator`, port 2222, config `/etc/kb/sshd_kb-operator.conf`) provides real host keys, `authorized_keys` parsing and PTY allocation, with `ForceCommand` landing the user in `kb-tui`, which talks to `kbd` over `kba.sock`. Notes:

- The config ships at `/etc/kb/sshd_kb-operator.conf`, **not** `/etc/ssh/sshd_config.d/`: the host's own `sshd` also reads that directory and would then bind 2222, making `sshd@kb-operator` fail with "Address already in use". (The dev `install.sh` flow still uses `sshd_config.d`.)
- The `operator` account needs `/bin/sh`; a `nologin` shell refuses `ForceCommand`.
- Keys are authorised with `kbctl ssh add-key`; sessions are audited via `RecordSSHSession`.
- This replaced an earlier in-process Go SSH server (`internal/ssh/`, deleted).

## Related

[Architecture](Architecture) · [Installation and Packaging](Installation-And-Packaging) · [Operations Runbook](Operations-Runbook) · [kb-checker](kb-checker)
