# Installation and Packaging

How KB ships: packages, systemd units, what install and upgrade do, and how it is tested on a real host. Canonical: `packaging/README.md`, `latex/field-manual/`.

## Release artifacts

Each GitHub release attaches a `.deb`, an Arch package, both field manuals (PDF) and `SHA256SUMS`.

| Target | Build on | Command | Output |
|---|---|---|---|
| Ubuntu / Debian | the **target distro** (binaries link the build host's glibc; it must not be newer than the target's) | `make build && packaging/deb/build-deb.sh` | `dist/kernel-borderlands_1.1.0_amd64.deb` |
| Arch | Arch | `cd packaging/arch && makepkg -f` | `kernel-borderlands-1.1.0-1-x86_64.pkg.tar.zst` |

`make install-pkg PREFIX=/usr DESTDIR=<stage>` is the single definition of what ships; both packages wrap it. Packaged binaries live in `/usr/bin`; the dev install (`packaging/install.sh`) puts them in `/usr/local/bin`.

## Units

| Unit | Role | Enabled by `kbctl up` |
|---|---|---|
| `kbd.service` | control plane (`Type=notify`) | yes |
| `kb-sensor.service` | eBPF sensor (`Requires=kbd`) | yes |
| `kbopd.service` | dashboard on `127.0.0.1:8082` | yes |
| `sshd@kb-operator.service` | operator SSH console, port 2222 | yes |
| `kbagents.service` | AADS swarm launcher | **no** (installed only) |
| `kb-checker.service` | watchdog | **no** (held down; `ConditionPathExists=/etc/kb/checker.enabled`) |

## What install and upgrade do

- Installs binaries, units and configs under `/etc/kb`. **Nothing is started.**
- Creates group `kb`, the `operator` account (shell `/bin/sh`), `/etc/kb`, and the SSH host key (`scripts/setup/provision.sh`).
- Generates `/etc/kb/api.env` with `KB_HTTP_API_TOKEN` (`root:kb`, `0640`).
- Runs `scripts/migrate-legacy.sh` (installed as `/usr/lib/kb/migrate-legacy.sh`): moves a legacy `/etc/ssh/sshd_config.d/kb-operator.conf` to `/etc/kb/sshd_kb-operator.conf.legacy`, repoints a legacy `sshd@kb-operator` unit, reloads the host `sshd`, restarts `sshd@kb-operator` unless stopped by hand, and **removes any `kb-checker` boot autostart**.
- `kba.sock` is made `root:kb` after bind so the `operator` account can reach it.
- The operator sshd config ships at `/etc/kb/sshd_kb-operator.conf`, not `sshd_config.d/` (which the host sshd also reads, causing a port-2222 clash).

## Dev install

```bash
./packaging/install.sh
```
Builds as your own user, `sudo make install`s to `/usr/local/bin`, provisions, installs units and the SSH config, reloads systemd and enables `kbd`, `kb-sensor`, `sshd@kb-operator`. It still references `kb-checker`; do **not** enable it ([kb-checker](kb-checker)). Expect several sudo prompts.

## Real-host acceptance (Ubuntu VM)

```bash
ssh -t HOST 'bash ~/kbinstaller.sh'              # install .deb, restart, run 34 checks
ssh -t HOST 'bash ~/kbuninstaller.sh [--remove-package]'
```
Sources: `packaging/vm-test/`. Checks cover installer and migration, API token and CORS, dashboard, services, the SSH console with a live `kbd` link, audit verify and the sensor. Last full run: **34/34 PASS**. The first real-host run found three bugs: sshd's empty capability set, the locked `operator` account, and `kba.sock` being `root:root`.

## Prerequisites on the target

x86_64, kernel with BTF (5.15+ recommended), `bpf` in the LSM list for enforcement ([Kernel Hook Points](Kernel-Hook-Points#enabling-bpf-lsm)), systemd. Do not install over a host whose `sshd@kb-operator` config you manage by hand without reading the migration notes.

## Uninstall

```bash
sudo kbctl down && sudo apt purge kernel-borderlands      # or: sudo pacman -R kernel-borderlands
```

## Field manuals

`latex/field-manual/` builds *The Kernel Borderlands* (LuaLaTeX; `make` → `build/KB-Field-Manual-{Arch,Ubuntu}.pdf`): install, the CLI reference and the step-by-step demonstration runbook.

## Related

[Quick Start](Quick-Start) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) · [Operations Runbook](Operations-Runbook)
