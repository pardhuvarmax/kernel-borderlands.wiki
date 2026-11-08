# Scripts and Tooling

Everything that is not a runtime subsystem. Owner: Karthik (testing and offensive security), with Pardhu, Tejaswini and Rupa collaborating.

## `scripts/`

| Directory | Purpose |
|---|---|
| `setup/` | `install.sh` (dev environment: packages, venv, libbpf, Go/Node/Rust) and `provision.sh` (creates group `kb`, `operator` user, `/etc/kb`, SSH host key) |
| `attack-lab/` | scenario runner, batch windows, labelling, exports, baselines, LID-DS runner: [Attack Lab](Attack-Lab) |
| `dataset/` | earlier dataset collection and labelling tools (`collect.py`, `label.py`, `split.py`). The legacy label scheme embedded scenario codes that leaked the answer; see [Learned Policies](Learned-Policies) |
| `zips/` | PPO containment checkpoint and training bundle archives (legacy; see [Learned Policies](Learned-Policies) for why the old checkpoints are not served) |

## Build system

Top-level `Makefile`:

| Target | Effect |
|---|---|
| `make build` | sensor, `kbd`, `kb-checker`, `kbctl`, MCP server, dashboard + `kbopd` |
| `make install` | install to `/usr/local/bin` (sudo) |
| `make install-pkg PREFIX=/usr DESTDIR=<stage>` | stage exactly what the packages ship |
| `make clean` | remove build output |

## Packaging

`packaging/` holds the systemd units, SSH config and wrapper, `.deb` builder (`deb/build-deb.sh`), Arch `PKGBUILD`, `migrate-legacy.sh`, and the real-host acceptance scripts (`vm-test/kbinstaller.sh`, `kbuninstaller.sh`). See [Installation and Packaging](Installation-And-Packaging).

## CI and automation (`.github/workflows/`)

| Workflow | Purpose |
|---|---|
| `ci.yml` | build and test on push/PR, one job per area: kb-control-plane (Go), kb-core (eBPF + loader, **build only**), kb-checker (Rust), kb-tui (Rust, with the embedded dashboard and protoc), kb-op Go tools (`kbctl`, `kb-mcp`), kb-dashboard |
| `deploy-site.yml` | build and deploy the GitHub Pages project site; team photos are injected from repository secrets, never committed |
| `retry-pages-deploy.yml` | re-runs the Pages deploy if "pages build and deployment" or "Deploy site" fails |

Actions are pinned to Node-24 releases (checkout v7, setup-go/node/python v7, pages actions v5/v6).

## Documentation and reports

- `docs/` is canonical ([Documentation Map](Documentation-Map)).
- `latex/field-manual/`: the field manuals (Arch and Ubuntu PDFs); `latex/paper/`: the paper.
- `dist/`: built packages and manuals (release assets).
- `datasets/`: committed compact tables only.
- `CHANGELOG.md`: required for every non-trivial change, with developer names.

## Conventions for tooling

- Never block on `sudo`: use `sudo -n` or timeout wrappers.
- Keep generated artefacts and large raw captures out of git (`.gitignore`).
- Commit authorship in the shared working copy uses `--author` ([Contributing](Contributing#commit-authorship)).

## Related

[Attack Lab](Attack-Lab) · [Getting Started](Getting-Started) · [Contributing](Contributing)
