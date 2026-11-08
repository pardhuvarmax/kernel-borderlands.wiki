# Getting Started (development)

Set up a machine to build, test and modify KB. To just *use* KB, see [Quick Start](Quick-Start). Canonical: `docs/getting-started/installation.md`, `requirements.md`, `docs/development/developer-commands.md`.

## Platforms

| Platform | Status |
|---|---|
| Ubuntu 24.04 LTS | primary development and test platform |
| Ubuntu 22.04 LTS | fully supported |
| Arch Linux | fully supported (packaged) |
| Other modern Linux | possible; may need package adjustments |
| Windows, macOS | **not supported** for kernel work; fine for frontend or docs only |

Development host: 16 GB RAM minimum (32 GB for the whole stack), 50 to 100 GB free, kernel 5.8+ with BTF. For attack-lab work use an **isolated VM** with snapshots. A GPU is only needed for model training, not to run KB.

## Toolchain

| Tool | Version |
|---|---|
| Git, Make | current |
| Clang/LLVM | 18+ |
| Go | **1.25+** (`go.mod`; toolchain auto-download works) |
| Rust | stable |
| Node.js | 20+ |
| Python | 3.11+ |
| libbpf, bpftool, libelf, zlib | vendored/built by the installer, plus kernel headers |

> **Do not** let a Nix profile's `clang`/`go`/`cargo` shadow the system toolchains; the BPF build then cannot see `/usr/include/bpf`. Build with `PATH=/usr/local/bin:/usr/bin`.

## Setup

```bash
git clone https://github.com/pardhuvarmax/kernel-borderlands
cd kernel-borderlands
chmod +x scripts/setup/install.sh && ./scripts/setup/install.sh
```

The installer installs system packages, creates the Python venv and dependencies, **clones and builds libbpf** (the repository intentionally does not include it), fetches Go modules, installs Node packages and prepares Rust. Re-run it to fix a missing libbpf.

## Build everything

```bash
make build            # sensor, kbd, kb-checker, kbctl, kb-mcp, dashboard + kbopd
make install          # to /usr/local/bin (sudo)
```

Or per subsystem:

| Subsystem | Build / test |
|---|---|
| kb-core | `cd kb-core && make` · `./tests/test_behavior` · `sudo ./build/kbd_sensor` |
| kb-control-plane | `cd kb-control-plane && go build -o bin/kbd cmd/kbd/main.go` · `go test -v -count=1 ./...` |
| kb-checker | `cd kb-checker && cargo build --release` · `cargo test` |
| kb-aads | `cd kb-aads && python -m venv venv && . venv/bin/activate && pip install -r requirements.txt` · `pytest` |
| kb-tui | `cd kb-op/kb-tui && cargo build --release` |
| kb-dashboard | `cd kb-op/kb-dashboard && npm install && npm run dev` |
| kb-mcp | `cd kb-op/kb-mcp && go build -o kb-mcp main.go` |
| kbctl | `cd kb-op/kbctl && go build -o kbctl .` |

## Run a dev stack by hand

```bash
# 1. control plane (creates the sockets; needs /run/kb writable)
cd kb-control-plane && go run cmd/kbd/main.go
# 2. sensor (root), in another terminal
cd kb-core && sudo ./build/kbd_sensor
# 3. optional
cd kb-aads && python main.py
cd kb-op/kb-dashboard && npm run dev
```

Start `kbd` **first**: the sensor connects to its sockets as a client. A full local walkthrough is `docs/development/full-pipeline-run-guide.md`. To install the dev stack as services: `./packaging/install.sh`.

## Tests at a glance

| What | Command |
|---|---|
| Behaviour engine | `kb-core/tests/test_behavior` |
| Control plane (in-memory SQLite) | `go test -v -count=1 ./...` |
| Attack-lab tooling | `python -m pytest scripts/attack-lab/tests` (no root, no gRPC) |
| AADS | `pytest` (Ray tests need a Ray-capable interpreter) |
| Real-host acceptance | `packaging/vm-test/kbinstaller.sh` (34 checks, needs sudo and a TTY) |

## Local environment gotchas

- Ray has no wheels for the newest Python; use a supported interpreter in a dedicated venv.
- Never pass `sudo` passwords to test scripts; use `sudo -n` and timeouts.
- Run kernel-touching tests on a VM. A bad LSM change can lock out `sudo`/PAM ([Release History](Release-History#lessons-the-sudopam-lockout-2026-07-17)).

## Next

[Contributing](Contributing) · [Architecture](Architecture) · [Scripts and Tooling](Scripts-And-Tooling)
