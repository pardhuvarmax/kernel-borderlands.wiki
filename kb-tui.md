# kb-tui: terminal console

**Language:** Rust (ratatui + tonic) · `kb-op/kb-tui/`. A keyboard-driven console served over SSH. **It is Rust, not Go/Bubble Tea**; earlier wiki text and some commands were wrong.

## Features

- Live process table with zone colours (green / yellow / red), filterable and sortable
- Real-time alert feed with severity colouring and evidence detail
- Telemetry header (events/s sparkline, active process count)
- Interactive query console (a small typed language over the gRPC API)
- Keyboard-driven containment with a confirmation modal
- Offline/demo mode with synthetic data when `/run/kb/kba.sock` is unreachable, clearly bannered

## Structure

```
kb-op/kb-tui/
├── build.rs        tonic-build codegen from kb-control-plane/proto/kb.proto
└── src/  main.rs  kb.rs  grpc.rs  app.rs  ui.rs  dash.rs  query.rs  demo.rs
```

## Build and run

```bash
cd kb-op/kb-tui
cargo build --release          # target/release/kb-tui
cargo run                      # local, talks to kba.sock directly
```

## Remote access: how SSH really works

`kbd` runs no SSH code. A dedicated `sshd@kb-operator.service` on port **2222** (config `/etc/kb/sshd_kb-operator.conf`) authenticates operators with real OpenSSH keys, allocates a PTY and `ForceCommand`-execs the console, which connects to `kbd` over `kba.sock` exactly as it does locally.

```bash
sudo kbctl ssh add-key ~/.ssh/id_ed25519.pub     # authorise (writes /etc/kb/authorized_keys)
sudo kbctl ssh up                                 # or part of: sudo kbctl up
ssh -p 2222 operator@host                         # or: kbctl ssh connect [host]
```

Sessions are recorded in the audit log (`RecordSSHSession`). The `operator` account needs `/bin/sh` (a `nologin` shell refuses `ForceCommand`) and group `kb` to reach `kba.sock`. If the console shows `[OFFLINE]`, check `kba.sock` group ownership ([Troubleshooting](Troubleshooting)).

## Related

[Operator Interfaces](Operator-Interfaces) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) · [kbctl Reference](kbctl-Reference)
