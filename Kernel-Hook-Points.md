# Kernel Hook Points

What the sensor instruments, why, and what it deliberately does not. Source of truth: the `SEC(...)` sections in `kb-core/ebpf/kbd_sensor.bpf.c`, plus `docs/architecture/hookpoints.md` (which also holds the proposal backlog).

> The hook inventory changed substantially since earlier wiki versions. Memory mapping is now a `sys_enter_mmap`/`sys_enter_mprotect` tracepoint pair (not `kprobe:mmap_region`); five **BPF-LSM** hooks enforce; `security_capable`, `process_vm_writev`, `ptrace`, TLS uprobes and an opt-in `sendmsg` byte counter exist.

## Implemented hooks

All live in the unified object `kbd_sensor.bpf.o`.

### Tracepoints

| Hook | Observes | Feeds |
|---|---|---|
| `tp/sched/sched_process_exec` | process execution; copies the exec path | process dimension; `EXEC_FROM_TMP`, `EXEC_FROM_PROC`, `SPAWNED_SHELL` |
| `tp/sched/sched_process_exit` | exit; triggers eviction and final counters | lifecycle, `process_exit` frame |
| `tracepoint/raw_syscalls/sys_enter` | every syscall number (counted, not emitted per event) | windowed syscall entropy (periodic scan) |
| `tracepoint/syscalls/sys_enter_openat` | file opens, matched against the sensitive-path list | file dimension; `SHADOW/PASSWD/SUDOERS/SSH_KEY_ACCESS` |
| `tracepoint/syscalls/sys_enter_connect` | outbound connections | network dimension; `OUTBOUND_CONNECT`, `NONSTANDARD_PORT`, `C2_CANDIDATE_PORT`, `RAPID_CONNECT_BURST`; also the `net_flow` feed |
| `tracepoint/syscalls/sys_enter_bind` | listeners | `BIND_LISTENER` |
| `tracepoint/syscalls/sys_enter_mmap`, `sys_enter_mprotect` | executable and writable mappings | memory dimension; `RWX_MAPPING`, `ANON_EXEC`, `WX_TRANSITION` |
| `tracepoint/syscalls/sys_enter_process_vm_writev` | cross-process memory writes | `PROCESS_VM_WRITE` (a Tier 1, never-dropped event) |
| `tracepoint/syscalls/sys_enter_ptrace` | `PTRACE_ATTACH`, `SEIZE`, `POKETEXT/POKEDATA/POKEUSR`, `SETREGS/SETFPREGS` on another process only | `PTRACE_USED` (event type 11) |

`ptrace` `TRACEME`, `CONT`, `SYSCALL` and `PEEK*` are intentionally ignored. The `sched:sched_process_ptrace` tracepoint named in early drafts does not exist.

### Kprobes

| Hook | Observes |
|---|---|
| `kprobe/commit_creds` | credential changes: uid/euid drops, root achieved, capability expansion |
| `kprobe/security_capable` | capability probing (`CAP_SYS_ADMIN`, `CAP_SYS_PTRACE`, `CAP_SYS_RAWIO`, `CAP_DAC_OVERRIDE`) by non-root users |
| `kprobe/security_socket_sendmsg` | **opt-in** (`KB_BYTES_SENT=1`): bytes sent on IPv4/IPv6 sockets, summed per process in a BPF map (no per-event output). Covers `sendto`, `sendmsg`, `sendmmsg` and `write` on a socket; not AF_UNIX |

### Uprobes: plaintext TLS (out of band)

Attached dynamically after the library is located; autoload is off by default so a missing library cannot fail start-up.

| Library | Function |
|---|---|
| OpenSSL `libssl.so` | `SSL_write` |
| GnuTLS `libgnutls.so` | `gnutls_record_send` |
| NSS `libnss3.so` | `PR_Write` |
| Go `crypto/tls` | register-ABI slices read from `/proc/[pid]/exe`; opt out with `KB_TLS_GO_UPROBE=0` |

Go TLS probes must convert a symbol's *virtual address* to a *file offset*; static non-PIE Go binaries differ by `0x400000`. Getting this wrong crash-looped `tailscaled` on the dev VM and was fixed in `elf_symbols.c` (commit `1efe00a`).

### BPF LSM: enforcement

| Hook | Role |
|---|---|
| `lsm/file_open` | sensitive-path reads (always flagged); `-EACCES` for contained processes at level ≥ 2; every open at level ≥ 3 |
| `lsm/bprm_check_security` | deny exec for contained processes |
| `lsm/socket_connect`, `lsm/socket_bind` | deny network for contained processes |
| `lsm/file_mprotect` | deny new executable memory at level ≥ 3 |

LSM directory prefix checks use a fully unrolled, bounded loop (`#pragma unroll`) to stay within verifier complexity. The sensor **probes for BPF-LSM support at start-up** and runs telemetry-only if it is missing instead of failing the whole object. See [Cross-Kernel Portability](Cross-Kernel-Portability) and "Enabling BPF LSM" below.

## Event delivery and overload behaviour

| Mechanism | Detail |
|---|---|
| Transport | `BPF_MAP_TYPE_RINGBUF` (default, kernel 5.8+); **perf-event-buffer fallback is a build-time choice** (`make KB_USE_PERFBUF=1`) because the two transports cannot coexist in one object |
| Token-bucket rate limiter | Protects the channel from storms |
| Priority tiers | **Tier 1, never dropped:** root gain (`commit_creds`), LSM denials, TLS plaintext uprobes, `process_vm_writev`, `execve`. **Tier 2, compressible:** repeated file opens, connects, normal mmaps. **Tier 3, filtered at source:** repetitive low-value reads |
| Loss accounting | Per-process dropped counts are carried to `kbd` as `dropped_events`, which sets `telemetry_gap` so models and analysts treat a gap as *missing* telemetry, not quiet behaviour |
| Selective self-filter | Only the syscall-sampling hook skips the sensor's own thread group (it makes tens of thousands of syscalls a second, about 110 sampled noise events/s). **Every other hook still reports the sensor like any process**: it never legitimately opens sensitive files, connects out or maps executable memory, so such an event is a strong hijack signal and is logged loudly as `[SENSOR][CRITICAL]`. |

Design: [`docs/specifications/ebpf_rate_limiting_design_spec.md`](https://github.com/pardhuvarmax/kernel-borderlands/blob/main/docs/specifications/ebpf_rate_limiting_design_spec.md).

## Sensitive paths

Tracked credential paths, compiled in as a **floor**: `/etc/shadow`, `/etc/sudoers`, `/root/.ssh/`. Matching checks the exact path, then each parent directory prefix (so `/root/.ssh/` covers files beneath it), and separately `/proc/<pid>/mem`. `/etc/passwd` is deliberately *not* in the floor list (it carries no credential material on shadow-password systems and nearly every UID-resolving tool opens it), though a `PASSWD_ACCESS` flag exists.

- Operators **add** paths via `sensitive_paths:` in `policy.yaml` (absolute, at most 63 bytes, not bare `/`). Additions are validated and pushed at sensor connect time; the floor can never be narrowed. The map is frozen after the start-up merge, so changes take effect on sensor (re)connect, not live.
- Detection is always on for every process; the hard block applies only to contained ones ([Containment Model](Containment-Model)).

## Enabling BPF LSM

```bash
grep CONFIG_BPF_LSM /boot/config-$(uname -r)     # expect CONFIG_BPF_LSM=y
cat /sys/kernel/security/lsm                      # is "bpf" listed?
```

If `bpf` is missing, add it to the boot parameters, regenerate the bootloader config and reboot:

```text
# /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash lsm=landlock,lockdown,yama,apparmor,bpf"
```
```bash
sudo update-grub && sudo reboot
cat /sys/kernel/security/lsm    # "bpf" now at the end
```

Without it the sensor still runs, **telemetry-only**. Full guide: `docs/architecture/enabling-bpf-lsm.md`.

## Proposal backlog (not implemented)

From `docs/architecture/hookpoints.md`, kept as ideas, in rough value order:

| Area | Candidates |
|---|---|
| Process | `do_execveat_common`, `kernel_clone` (CLONE_NEWUSER abuse) |
| Credentials | `set_user`, `override_creds`/`revert_creds` |
| Memory/injection | `__do_mmap`, `uprobe:dlopen`, `vfs_write` on `/proc/*/mem` |
| Files | `lsm:inode_rename`, `security_inode_create` in `/etc`, `/bin`, `/lib` |
| Network | `tcp_connect`, `udp_sendmsg` (DNS exfil / UDP C2), privileged-port `socket_bind` |
| Kernel integrity | `kallsyms_lookup_name`, `ftrace_set_filter`, module ref counting |
| Persistence | `mod_timer`, unusual softirq vectors |

The doc's own priority call: `process_vm_writev` (done), `security_capable` (done), `do_execveat_common` and the `/proc/*/mem` write hook cover the injection and privilege-probing patterns the original set left partly blind.

## Related

[Behavior Engine](Behavior-Engine) · [Cross-Kernel Portability](Cross-Kernel-Portability) · [kb-core](kb-core) · [Wire Protocol](Wire-Protocol)
