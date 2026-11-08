# Operations Runbook

Day-to-day operation of an installed KB. Assumes the packages from [Installation and Packaging](Installation-And-Packaging).

## Daily checks

```bash
kbctl status                         # every unit; kb-checker "under maintenance" is expected
kbctl stats                          # events/s, active processes
kbctl audit verify                   # chain intact?
journalctl -u kbd -u kb-sensor --since "1 hour ago" | tail
cat /sys/kernel/security/lsm         # "bpf" present => enforcement available
```

Healthy signs: `kbd` and `kb-sensor` active; the sensor's 30 s summary shows few or no drops; `audit verify` reports an intact chain. `dropped_events` rising means telemetry loss, so scores for affected processes are less trustworthy.

## Start, stop, restart

```bash
sudo kbctl up        # kbd, sensor, dashboard, SSH console
sudo kbctl down      # reverse order; does not disable
sudo systemctl restart kbd     # the sensor reconnects and receives rules/paths/workloads again
```

Restarting `kbd` rebuilds L1 from L2 before ingestion resumes. Restarting the sensor drops its in-kernel containment state; re-apply if needed.

## Change policy without a restart

| Change | Command |
|---|---|
| `policy.yaml` (thresholds, `auto_terminate`, `known_destinations`, extra `sensitive_paths`, allowlist) | `kbctl policy reload` |
| Protected workloads (`workloads.yaml`) | `kbctl workload reload` |
| `rules.yaml` | restart the sensor connection (rules are pushed on connect) |

Sensitive paths take effect on sensor (re)connect, not live.

## Observe-only mode

Use it to evaluate detections, capture data, or soak a new rule set without anything being throttled or killed.

```bash
sudo systemctl edit kbd            # add:  [Service]  Environment=KB_OBSERVE_ONLY=1
sudo systemctl restart kbd
# ... work ...
sudo systemctl revert kbd && sudo systemctl restart kbd     # REMOVE it afterwards
```
- BORDERLANDS throttle, `auto_terminate` and exfil auto-NAMESPACE become `OBSERVE_ONLY_WOULD_*` audit entries.
- Operator and agent containment still work.
- `kbd` logs a loud warning at start while it is on. **Never leave it on silently**, and get the owner's go-ahead on shared systems.

## Containing a process by hand

```bash
kbctl process isolate --pid 4242 --level SECCOMP --reason "suspected reverse shell"
```
Prefer the least level that works (CGROUP → SECCOMP → NAMESPACE → TERMINATE). The sensor's CPM/CWP gates may refuse; the refusal is audited (`CONTAINMENT_REFUSED_BY_SENSOR`). Release from the dashboard (**restore**) or TUI. See [Containment Model](Containment-Model).

## Handling a false positive

1. Confirm in the dashboard/TUI which rule and reason fired (`KB_REASON_*`).
2. If a process is being throttled wrongly: release it (restore).
3. For a trusted **system** binary: add it to `allowlist.yaml` (verified-path rules apply) and `kbctl policy reload`.
4. For *your own* mission-critical application: register it in `workloads.yaml` (use `identity_tier: hash` for sensitive services) and `kbctl workload reload` ([CPM and CWP](CPM-And-CWP)).
5. For a noisy rule: keep `auto_terminate: false`, consider adjusting `rules.yaml`, and re-test in observe-only.
6. Report persistent false positives with the rule name and the evidence flags (they are the debugging key).

Expect SUSPICIOUS to be noisy on hosts that run admin tooling ([Evaluation Results](Evaluation-Results)); BORDERLANDS has not fired on benign lab work.

## Responding to a real alert

1. `BORDERLANDS_ENTRY` raised: the CGROUP throttle is applied automatically (unless allowlisted/observe-only).
2. Inspect the process tree and evidence in the console; do not kill reflexively.
3. Escalate by hand (`SECCOMP`/`NAMESPACE`) to cut network/exec while you investigate.
4. `TERMINATE` only after you accept it is irreversible; confirm the audit shows `applied`.
5. Export evidence: `kbctl audit export > incident-$(date +%F).json`; verify the chain first.

## Operator access

```bash
sudo kbctl ssh add-key /path/key.pub        # authorise
kbctl ssh status                            # is sshd@kb-operator up on :2222?
```
Rotate the dashboard token by regenerating `/etc/kb/api.env` and restarting `kbd`. Remove a key by editing `/etc/kb/authorized_keys`. Every SSH console session is audited.

## Backup and state

| What | Where | Note |
|---|---|---|
| State and audit | `/var/lib/kbd/state.db` (SQLite WAL) | copy with `kbd` stopped, or use `sqlite3 .backup`; keep the `-wal` and `-shm` files consistent |
| Config | `/etc/kb/` | back up `policy.yaml`, `rules.yaml`, `workloads.yaml`, `allowlist.yaml`, `api.env` (secret) |
| Before replacing binaries | `/usr/bin/kbd`, `kbd_sensor` | take a dated copy; installs over live units are risky |

## Upgrading

Install the new package; units are not auto-started and `migrate-legacy.sh` runs. Then `sudo kbctl up`, `kbctl status`, `kbctl audit verify`. A manual `systemctl start kb-checker` survives upgrades; the autostart removal does too.

## The kb-checker hold

Do not enable it. Leave `/etc/kb/checker.enabled` absent. If something has started it, `sudo systemctl disable --now kb-checker`.

## Shared lab VMs

If several people use one VM: message before changing `kbd`/`kb-sensor` state, installing binaries, running captures or changing the network posture; state what you have and have not changed; verify a peer's "done" report yourself; one operator's approval never extends to another's action.

## Related

[Troubleshooting](Troubleshooting) · [Configuration Reference](Configuration-Reference) · [kbctl Reference](kbctl-Reference) · [Security Model](Security-Model)
