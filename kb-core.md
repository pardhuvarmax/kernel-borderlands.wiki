# kb-core: the eBPF sensor

**Language:** C (eBPF CO-RE + userspace) · **Lead:** Pardhu Varma · **Collaborator:** Karthik (systems integration, testing). The Ring 0 observation and enforcement layer. README: `kb-core/README.md`.

## What it is

One BPF object (`kbd_sensor.bpf.c`) plus one userspace daemon (`kbd_sensor`) that loads it, runs the behaviour engine and talks to `kbd`. Hooks and enforcement: [Kernel Hook Points](Kernel-Hook-Points). Rules and states: [Behavior Engine](Behavior-Engine). Wire: [Wire Protocol](Wire-Protocol).

## Layout

```
kb-core/
├── ebpf/kbd_sensor.bpf.c          all hooks, maps, rate limiter, self-filter
├── userspace/
│   ├── sensor/kbd_sensor.c        loader, event loop, containment handler, CPM/CWP gates, ELF symbol parsing
│   ├── behavior/                  kb_evidence.c, kb_rules.c, kb_behavior.c, kb_scoring.c
│   └── bridge/kb_bridge.{h,c}     UDS client, packed wire structs
├── include/                       kb_scoring.h, kb_behavior.h, kb_evidence.h, kb_rules.h, vmlinux.h
├── tests/                         test_behavior.c, test_all_hooks.sh, CPM/CWP live tests
└── Makefile
```

## Responsibilities

| Area | Detail |
|---|---|
| Telemetry | tracepoints, kprobes, TLS uprobes, ring buffer (perf fallback), token-bucket limiter, loss accounting |
| Behaviour | 64-bit evidence mask, 19 rules, 7-state machine, advisory EMA score |
| Enforcement | five BPF-LSM hooks driven by `contained_pids_map`; sole writer of that map |
| Gates | CPM and CWP, then `containment_ack` back to `kbd` |
| Registries | sensitive-path map (frozen after the start-up merge), protected PIDs/executables, protected workloads |
| TLS inspection | OpenSSL, GnuTLS, NSS and Go plaintext, out of band |
| In-context hijack protection | `/proc/*/mem` access flagging, `process_vm_writev`, `ptrace`, `security_capable` probing |
| Counters | per-process sensitive-file/credential/drops/sequence/bytes counters (msg 11) |

## Build and run

```bash
cd kb-core
make clean && make                     # builds BPF object, skeleton and userspace
sudo ./build/kbd_sensor                # root required
make KB_USE_PERFBUF=1 kbd_sensor       # perf-buffer build for kernels < 5.8
./tests/test_behavior                  # unit tests
./tests/test_all_hooks.sh              # live hook triggers; never pass sudo passwords to it
```

Prerequisites: clang/LLVM 18+, `bpftool`, libelf, zlib, libbpf (vendored/built by the installer), BTF at `/sys/kernel/btf/vmlinux`, BPF-LSM in the boot LSM list for enforcement. Build from a clean `PATH` (system toolchains): a Nix profile's `clang` cannot see `/usr/include/bpf`.

## Operational notes

- The sensor is a **separate process**; under systemd it is `kb-sensor.service` (`Requires=kbd.service`). It runs hardened (`-fstack-protector`, PIE, RELRO, `-z now`).
- Environment toggles: `KB_BYTES_SENT`, `KB_SENSOR_EXIT_STATE`, `KB_TLS_GO_UPROBE`, `KB_SENSOR_VERBOSE` ([Configuration Reference](Configuration-Reference)).
- It prints a **30 s summary** (drops, skipped self-syscalls, exit-state counts) and logs `[SENSOR][CRITICAL]` if the sensor itself does something it should never do.
- Overhead measured with every program loaded: see [Evaluation Results](Evaluation-Results).

## Invariants for contributors

- Verifier-safe code only: bounded/unrolled loops, bounds-checked map access.
- CO-RE reads only; no hard-coded offsets.
- Shared structs `__attribute__((packed))` and byte-identical to Go; static-assert sizes.
- Do not set `s->zone` outside the behaviour engine's state mapping; never classify zones in `kb_scoring.c`.
- Test LSM changes by containing a disposable process, never by probing real `/etc/sudoers` ([lesson](Release-History#lessons-the-sudopam-lockout-2026-07-17)).

## Known gaps

`kbd` has no sender for CPM protected-exec pushes (msg 7). `SECCOMP_BYPASS_ATTEMPT` and `UNUSUAL_SYSCALL_SEQ` flags are defined but not described as wired. Hook backlog: [Kernel Hook Points](Kernel-Hook-Points#proposal-backlog-not-implemented).

## Related

[Architecture](Architecture) · [CPM and CWP](CPM-And-CWP) · [Cross-Kernel Portability](Cross-Kernel-Portability) · `docs/reports/kb-core/`
