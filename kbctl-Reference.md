# kbctl Reference

`kbctl` is the Cobra-based command-line client in `kb-op/kbctl/`. It drives the whole stack from one place: service lifecycle (via systemd), the gRPC API on `/run/kb/kba.sock`, and the SSH console. Build: `cd kb-op/kbctl && go build -o kbctl .` (several source files; `go build main.go` fails). Full generated reference lives in the field manual (`make help` regenerates it from the binaries).

Commands that start services or write `/etc/kb` need `sudo`; gRPC commands need membership of group `kb` (access to `kba.sock`).

## Stack lifecycle

| Command | Effect |
|---|---|
| `sudo kbctl up` | enable and start `kbd`, `kb-sensor`, the dashboard and the SSH console. **`kb-checker` stays down** (maintenance hold) |
| `sudo kbctl down` | stop the whole stack in reverse boot order (does not disable it) |
| `kbctl status` | state of every KB unit; labels `kb-checker` "under maintenance and repairs" |

## Process and zone control

| Command | Effect |
|---|---|
| `kbctl process isolate --pid N [--level L] [--reason TEXT]` | contain a process. `--level` is `CGROUP`, `SECCOMP`, `NAMESPACE` (default) or `TERMINATE`; the reason is recorded in the audit log. Goes through the same CPM/CWP gates and acks as any request |
| `kbctl zone override` | relabel a tracked process's zone in `kbd`'s L1 (does not change kernel enforcement; audited) |
| `kbctl stats` | global telemetry volumes and active process counts |

## Policy and workloads

| Command | Effect |
|---|---|
| `kbctl policy reload` | re-read `policy.yaml` (and the allowlist), re-push sensitive paths |
| `kbctl workload reload` | re-read `workloads.yaml` and push the CWP registry live to every connected sensor |
| `kbctl workload keygen` | generate an Ed25519 keypair for signing `workloads.yaml` |
| `kbctl workload sign <workloads.yaml>` | sign a registry for `kbd --workloads-pubkey` |

## Audit

| Command | Effect |
|---|---|
| `kbctl audit verify` | verify the SHA-256 hash chain; reports the first broken link |
| `kbctl audit export` | export the full audit log as JSON |

## Operator surfaces

| Command | Effect |
|---|---|
| `kbctl dashboard up` / `down` / `status` | enable+start, stop+disable, or check the web dashboard (`kbopd`) |
| `kbctl dashboard open` | start it if needed and open it in the browser (token passed as a URL fragment) |
| `kbctl dashboard url [--token]` | print the URL; with `--token` it includes the API token: **treat the output as a secret** |
| `kbctl tui` | run the terminal UI in this shell (same binary the SSH console serves) |
| `sudo kbctl ssh add-key <pubkey-file\|->` | authorise an operator public key in `/etc/kb/authorized_keys` |
| `kbctl ssh up` / `down` / `status` | manage `sshd@kb-operator` |
| `kbctl ssh connect [host]` | open the TUI over SSH (default `127.0.0.1`, port 2222) |

(`kbctl ssh session-start` / `session-end` are hidden helpers called by the SSH wrapper to audit sessions.)

## Typical sessions

```bash
sudo kbctl ssh add-key ~/.ssh/id_ed25519.pub && sudo kbctl up
kbctl status
kbctl dashboard open          # or: kbctl ssh connect
kbctl audit verify
sudo kbctl down
```

Edit `policy.yaml`, then `kbctl policy reload`. Change protected apps, then `kbctl workload reload`.

## Related

[Operations Runbook](Operations-Runbook) · [API Reference](API-Reference) · [Operator Interfaces](Operator-Interfaces) · [CPM and CWP](CPM-And-CWP)
