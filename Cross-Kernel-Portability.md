# Cross-Kernel Portability

KB targets **kernel capabilities, not kernel version numbers**. One compiled sensor object is meant to load correctly across kernels through BTF relocations: no per-kernel rebuilds, no DKMS, no header matching at deploy time. Canonical doc: `docs/architecture/cross-kernel-portability.md`.

## CO-RE in one minute

```mermaid
flowchart LR
    SRC["kbd_sensor.bpf.c + vmlinux.h"] -->|"clang -target bpf, BTF"| OBJ["kbd_sensor.bpf.o (compiled once)"]
    OBJ --> LOAD["libbpf loader on the target host"]
    BTF["/sys/kernel/btf/vmlinux"] --> LOAD
    LOAD -->|"CO-RE relocations: task_struct, cred fields"| KERN["verifier accepts, programs attach"]
```

- **BTF** (`/sys/kernel/btf/vmlinux`) describes the running kernel's types; libbpf rewrites field offsets at load time (for example `cred->uid`).
- **Safe kernel access** goes through CO-RE read helpers (`BPF_CORE_READ`), never hard-coded offsets.
- **Runtime feature detection** (libbpf probes) decides what to load, so the same binary degrades gracefully instead of failing.

## What the sensor checks at start-up

| Check | If missing |
|---|---|
| BTF availability | initialisation stops before any program loads |
| Program and map types, helpers | affected optional programs are skipped |
| **BPF-LSM** (`libbpf_probe_bpf_prog_type(LSM)` and the `bpf` entry in `/sys/kernel/security/lsm`) | the five `lsm/*` hooks are not loaded; **telemetry-only mode** (no hard containment) |
| Ring buffer | use a build with the **perf-buffer fallback** (see below) |
| TLS libraries (OpenSSL, GnuTLS, NSS, Go) | their uprobes simply do not attach |

## Compatibility matrix

| Kernel | eBPF | BTF | CO-RE | Status |
|---|---|---|---|---|
| < 4.18 | no | no | no | Unsupported |
| 4.18 to 5.1 | yes | no | no | Unsupported |
| 5.2 to 5.7 | yes | partial | partial | Experimental |
| **5.8 to 5.14** | yes | yes | yes | **Supported** (documented minimum) |
| **5.15 to 6.x** | yes | yes | yes | **Recommended** |
| Latest mainline | yes | yes | yes | Fully supported |

> **Documented floors differ.** The architecture docs state **5.8** as the minimum (ring buffer). The project site states **5.10+ with BTF** for the full feature set, and recommends 5.15+. Plan for 5.15 or newer; verify anything older on your own host. Vendor kernels with backports (Ubuntu 22.04's 5.15, RHEL 9's 5.14) are judged by runtime capability, not version.

### Perf-buffer fallback (older kernels)

`BPF_MAP_TYPE_RINGBUF` needs 5.8. For older kernels build the sensor with:

```bash
cd kb-core && make KB_USE_PERFBUF=1 kbd_sensor
```

This is a **build-time** choice (the two transports cannot coexist in one object). It was added after standing up the sensor inside an Ubuntu 20.04 / kernel 5.4 guest for a CVE reproduction, where the ring-buffer-only sensor failed outright.

## Distributions

| Distribution | Status |
|---|---|
| Ubuntu 24.04 LTS | primary development and test platform |
| Ubuntu 22.04 LTS | fully supported, recommended LTS target |
| Arch Linux | fully supported, packaged and tested |
| Debian 12+, Fedora 40+, openSUSE Tumbleweed | supported by design |
| RHEL 9, Rocky 9, AlmaLinux 9, Oracle Linux 9, Amazon Linux 2023 | supported; verify BTF on vendor kernels |
| Alpine, NixOS | experimental |

"Packaged and tested" in this project means the `.deb` and Arch packages exist and have been run on Ubuntu 22.04/24.04 and Arch. Others are expected to work but are not release-tested. Architecture: **x86_64** only today.

## Unsupported

Kernels older than 5.8 without the perf-buffer build, kernels without eBPF or BTF, systems where CO-RE relocation cannot be performed, and custom kernels missing required program or map types. Initialisation exits before loading anything if a mandatory requirement fails.

## Portability guidelines for contributors

- Write verifier-safe code: bounded loops, bounds-checked map and array access, `#pragma unroll` for fixed iteration.
- Read kernel structures only through CO-RE helpers.
- Do not autoload programs whose library or kernel capability may be absent (uprobes, LSM): set `autoload = false` and attach dynamically.
- Test on at least one older-LTS and one current kernel before merging a new hook.

## Related

[Kernel Hook Points](Kernel-Hook-Points) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
