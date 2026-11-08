# Troubleshooting

Symptom → cause → fix, drawn from real incidents recorded in the changelog. Start with `kbctl status` and `journalctl -u kbd -u kb-sensor`.

## Services and sockets

| Symptom | Cause | Fix |
|---|---|---|
| Console shows `[OFFLINE]`; `kbctl` "permission denied" on `kba.sock` | `kba.sock` created `root:root`; your account is not in group `kb` | the unit runs `chgrp kb` after bind; check `ls -l /run/kb/kba.sock`; add the user to group `kb` and re-login |
| `sshd@kb-operator` fails with "Address already in use" on 2222 | its config sits in `/etc/ssh/sshd_config.d/`, so the host `sshd` also binds 2222 | move it to `/etc/kb/sshd_kb-operator.conf` (the package does; run `/usr/lib/kb/migrate-legacy.sh`) |
| SSH login succeeds then drops | `operator` has a `nologin` shell, so `ForceCommand` is refused | give it `/bin/sh` |
| SSH console cannot start `kb-tui` | sshd's empty capability set / missing wrapper | reinstall the package (fixed in 1.0) |
| `kb-sensor` will not start | `kbd` not up (sensor `Requires=kbd`) or sockets missing | `systemctl start kbd`, then sensor |
| `wire version mismatch` in `kbd` log | sensor and `kbd` built from different wire versions | rebuild/install both from the same commit |
| `kb-checker` active again | something started it | `sudo systemctl disable --now kb-checker`; keep `/etc/kb/checker.enabled` absent |

## Sensor

| Symptom | Cause | Fix |
|---|---|---|
| `libbpf: map 'kb_events': failed` on an old kernel | ring buffer needs 5.8+ | rebuild with `make KB_USE_PERFBUF=1 kbd_sensor` |
| Sensor runs but nothing is ever blocked | `bpf` not in `/sys/kernel/security/lsm`, so the sensor is telemetry-only | enable BPF LSM ([Kernel Hook Points](Kernel-Hook-Points#enabling-bpf-lsm)) and reboot |
| `kbd_sensor__attach` hard-fails on an LSM hook | old build assumed LSM | current builds probe and skip; upgrade |
| BTF errors at load | kernel lacks `/sys/kernel/btf/vmlinux` | use a BTF-enabled kernel or distro |
| Host freezes or `tailscaled` crash-loops after starting the sensor | Go TLS uprobes used a symbol *virtual address* as a file offset (static non-PIE Go binaries differ by `0x400000`) | fixed in commit `1efe00a`; as a workaround `KB_TLS_GO_UPROBE=0` |
| Journal flood / VM freeze under load | unbounded sensor logging in early builds | current unit sets `LogRateLimitIntervalSec=10s`, `LogRateLimitBurst=200`; drop vCPU count on thermally constrained hosts |
| Many `dropped_events` | event storm beyond the rate limiter | expected under overload; Tier 1 events are never dropped; `telemetry_gap` is set on affected processes |

## Containment

| Symptom | Cause | Fix |
|---|---|---|
| `sudo` and PAM fail after a test | the LSM block was applied to every process (pre-fix build) | updated builds scope the block to *contained* processes. Recovery needs root another way (console/rescue); test only with disposable processes |
| A restore in the dashboard does not free the process | pre-fix: only `kbd`'s store was updated | level-0 now deletes the kernel map entry; upgrade |
| TERMINATE did nothing | sensor refused (CPM/CWP), no ack within 3 s, or the PID is locked out for 30 s | check audit for `CONTAINMENT_REFUSED_BY_SENSOR`; retry after the lock-out |
| A protected app was still contained | not registered, or `identity_tier: hash` and the binary was upgraded | `kbctl workload reload` after upgrades |
| Automatic containment not happening | `KB_OBSERVE_ONLY=1`, allowlisted, or the sensor refused | check `kbd` start-up warning and audit entries |

## HTTP and dashboard

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard action buttons do nothing / HTTP 503 "API token not configured" | `KB_HTTP_API_TOKEN` unset | the package writes `/etc/kb/api.env`; for dev set the variable; open via `kbctl dashboard open` |
| HTTP 401 | wrong/missing Bearer token | reopen with `kbctl dashboard open` |
| Browser CORS error | origin not allowed | set `KB_HTTP_CORS_ORIGIN` (packaged default is the `:8082` dashboard) |
| gRPC tile "offline" in an old build | the status page dialled TCP :50051 instead of the UDS | fixed; upgrade |

## Build and test

| Symptom | Cause | Fix |
|---|---|---|
| BPF build cannot find `bpf/*.h` | a Nix `clang`/`go`/`cargo` shadows system toolchains | `PATH=/usr/local/bin:/usr/bin` |
| `.deb` fails on the target with glibc errors | built on a newer glibc | build on the target distro |
| `sql: database is closed` in tests | background L2 worker still draining at `Close()` | respect the `l2Done` barrier |
| `go build main.go` fails for kbctl | several source files | `go build -o kbctl .` |
| Ray import/wheel errors | newest Python has no Ray wheels | use a supported interpreter in a venv |
| LID-DS image build fails on a missing directory | helper script ran with system `python3` | run it with the checkout's `venv37/bin/python3` |

## Data and audit

| Symptom | Fix |
|---|---|
| `audit verify` reports a broken link | stop; preserve `state.db` and its WAL; export what you can; treat as possible tampering until explained |
| Corpus has `{"gap":true}` markers | telemetry gap, not quiet behaviour; do not treat as benign |

## Still stuck?

Collect `kbctl status`, `journalctl -u kbd -u kb-sensor`, `uname -r`, `cat /sys/kernel/security/lsm`, the package version, and the sensor's last 30 s summary. Open a bug report with those ([Contributing](Contributing#filing-issues)); report vulnerabilities privately ([Security Model](Security-Model#reporting-vulnerabilities)).
