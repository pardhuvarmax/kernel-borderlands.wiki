# Quick Start

Install a release package, bring the stack up, see a process move through zones, and shut down. About 10 minutes on a prepared host. For building from source see [Getting Started](Getting-Started).

> **Run only on a host or VM you are prepared to restrict.** KB can throttle, block and kill processes. A disposable Ubuntu 24.04 VM is ideal. Prefer a VM you can snapshot.

## 1. Check the host

```bash
uname -r                               # kernel 5.15+ recommended (5.8 minimum documented)
ls /sys/kernel/btf/vmlinux             # BTF must exist
cat /sys/kernel/security/lsm           # is "bpf" in the list?
```

If `bpf` is missing, KB still runs **telemetry-only** (no hard containment). To enable enforcement see [Kernel Hook Points](Kernel-Hook-Points#enabling-bpf-lsm) and reboot. Supported: x86_64, Ubuntu 22.04/24.04 and Arch Linux are packaged and tested.

## 2. Install

Packages are GitHub Release assets (`.deb`, Arch `.pkg.tar.zst`, field manuals, `SHA256SUMS`). Verify the checksum, then:

```bash
sudo apt install ./kernel-borderlands_*.deb          # Ubuntu / Debian
# or
sudo pacman -U kernel-borderlands-*.pkg.tar.zst      # Arch
```

Nothing starts on install. Package builds link the build host's glibc, so use the package built for your distribution.

## 3. Authorise yourself and start

```bash
sudo kbctl ssh add-key ~/.ssh/id_ed25519.pub         # lets you into the SSH console
sudo kbctl up                                        # kbd, kb-sensor, dashboard, SSH console
kbctl status                                         # kb-checker is expected to show "under maintenance"
```

## 4. Look at it

```bash
kbctl dashboard open        # browser dashboard on 127.0.0.1:8082
kbctl ssh connect           # or the terminal console over SSH :2222
kbctl stats
```

## 5. Watch a transition (safe demo)

In a second shell, generate benign-but-notable behaviour, for example a non-interactive shell that makes a connection, and watch the process appear in the Processes view moving from SAFE towards SUSPICIOUS. Use [observe-only mode](Operations-Runbook#observe-only-mode) if you want to see what *would* happen without anything being throttled.

Do **not** test by reading real `/etc/shadow` from a contained shell on a machine you still need; use a disposable process ([Containment Model](Containment-Model)).

## 6. Verify the audit chain

```bash
kbctl audit verify
kbctl audit export > audit.json
```

## 7. Stop

```bash
sudo kbctl down
sudo apt purge kernel-borderlands          # or: sudo pacman -R kernel-borderlands
```

## If something is off

| Symptom | See |
|---|---|
| `kbctl` says permission denied on `kba.sock` | join group `kb`, [Troubleshooting](Troubleshooting) |
| Console shows `[OFFLINE]` | [Troubleshooting](Troubleshooting) |
| Sensor starts but nothing is blocked | BPF LSM is not enabled |
| Dashboard buttons do nothing | API token missing, [API Reference](API-Reference#authentication-and-cors) |

The full step-by-step demonstration runbook, with expected output, is in the field manual (`dist/KB-Field-Manual-Ubuntu.pdf`, `…-Arch.pdf`).

## Next

[Architecture](Architecture) · [Operations Runbook](Operations-Runbook) · [Installation and Packaging](Installation-And-Packaging)
