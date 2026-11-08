# Wire Protocol: `kbd_sensor` ↔ `kbd`

The binary protocol between the C sensor and the Go control plane. **Locked contract**: the packed structs on both sides must stay byte-identical. Canonical doc: `docs/development/core-control/wire-protocol.md` (rewritten for wire version 3). Code: `kb-core/userspace/bridge/kb_bridge.{h,c}` and `kb-control-plane/internal/ipc/{wire,types,rules,cwp,sensitive_paths}.go`.

## Framing

```
[ 4 bytes LE uint32 length ][ payload of exactly that many bytes ]

payload starts with kb_wire_header (4 bytes):
  uint16 magic    = 0x4B42        ("KB", little endian)
  uint8  version  = 3             (KB_WIRE_VERSION / WireVersion)
  uint8  msg_type
```

The length covers the payload only. All integers are little endian. All structs are `__attribute__((packed))` in C and decoded field by field in Go. `kbd` **rejects** a frame whose magic or version is wrong ("wire version mismatch").

## Two sockets, two directions

| Socket | Direction | Message types |
|---|---|---|
| `/run/kb/kbd.sock` | sensor → `kbd` (telemetry, one way) | 1, 2, 4, 9, 11 |
| `/run/kb/kbct.sock` | `kbd` → sensor (control) and the sensor's reply | 3, 5, 6, 7, 8 down; **10 (ack) back up** |

They are split so a telemetry burst can never stall or kill containment delivery. On the original single socket, a full telemetry send buffer could delay or lose an ack and a failed write used to tear the telemetry connection down. See [Sockets and Boot Sequence](Sockets-And-Boot-Sequence).

> **Doc drift to be aware of.** The canonical wire doc's *Socket Paths* footer still lists msg 10 under `kbd.sock`, while its own msg 10 section (and the code) says acks go back on `kbct.sock`. Follow the code and the msg 10 section.

## Message catalogue

| Type | Name | Dir | Size | Notes |
|---|---|---|---|---|
| 1 | `ProcessState` | sensor → kbd | **128 B** | sent every 20 events per PID |
| 2 | `ZoneTransition` | sensor → kbd | **40 B** | on every zone change; carries `start_time_ns` |
| 3 | Rules payload | kbd → sensor | n × **220 B** `kb_wire_attack_rule` | compiled from `rules.yaml`, sent at connect |
| 4 | `ProcessExit` | sensor → kbd | 20 B | triggers L1/L2 eviction |
| 5 | `ContainmentCmd` | kbd → sensor | 76 B | level 0 to 4 plus a 64-byte reason |
| 6 | Sensitive paths | kbd → sensor | 8 + 64·n | additive to the compiled-in floor, at connect |
| 7 | CPM protected-exec registry | kbd → sensor | 8 + 64·n | **receiver only; `kbd` has no sender yet** |
| 8 | CWP workload registry | kbd → sensor | 8 + 97·n | at connect and on `kbctl workload reload` |
| 9 | `NetFlow` | sensor → kbd | 24 B | one per `connect()`; no byte count |
| 10 | `ContainmentAck` | sensor → kbd | 16 B | reply to every msg 5 |
| 11 | `ProcessCounters` | sensor → kbd | 48 B | additive in v3; ignored by older `kbd` |

> **msg_type 3 is double-booked on the Go side.** `rules.go` uses it for the rules payload, and an older `MsgTypeContainmentCmd` definition in `types.go` also claims 3. The active containment command is msg 5; `6` was the first genuinely free value for new frames. A known landmine, not yet cleaned up.

## Struct layouts

### msg 1: `ProcessState` (128 B)

```
kb_wire_header hdr                4
uint32 pid                        4
uint32 ppid                       4
uint32 uid                        4
char   comm[16]                  16
uint64 start_time_ns              8
uint64 last_updated_ns            8
double dim_score[6]              48   [process, syscall, privilege, file, network, memory]
double composite_score            8
double ema_score                  8
double syscall_entropy_lifetime   8   advisory only
uint32 zone                       4   0 SAFE, 1 SUSPICIOUS, 2 BORDERLANDS
uint32 event_count                4
                                128
```

### msg 2: `ZoneTransition` (40 B)

```
kb_wire_header hdr   4
uint32 pid           4
uint64 start_time_ns 8   PID-reuse guard (added in the v3 bump)
uint32 from_zone     4
uint32 to_zone       4
double score         8
uint64 ts_ns         8
                    40
```

### msg 4: `ProcessExit` (20 B)  ·  msg 5: `ContainmentCmd` (76 B)

```
ProcessExit:  hdr 4 | pid 4 | exit_time_ns 8 | exit_code 4
ContainmentCmd: hdr 4 | pid 4 | level 4 (0 None,1 Cgroup,2 Seccomp,3 Namespace,4 Terminate) | reason[64]
```
`reason` is printed with `%.64s` on the C side because it crossed a process boundary and may lack a NUL.

### msg 9: `NetFlow` (24 B)  ·  msg 10: `ContainmentAck` (16 B)

```
NetFlow:  hdr 4 | pid 4 | daddr 4 (IPv4, network order) | dport 2 (host order) | reserved 2 | ts_ns 8
Ack:      hdr 4 | pid 4 (echo) | level 4 (echo) | decision 4 (enum kb_ack_decision)
```
Decision codes 0 to 7: see [Containment Model](Containment-Model#the-pipeline). The ack is matched to a waiting TERMINATE on `(pid, level)`; there is no sequence number.

### msg 11: `ProcessCounters` (48 B, `_Static_assert`ed in C)

```
hdr 4 | pid 4 | start_time_ns 8 | window_end_ns 8
sensitive_file_count 4 | cred_change_count 4 | bytes_sent_kib 4 | dropped_events 4
seq_signature 4 | flags 4
```
- Sent from userspace **at most once per second per PID, only when a counter changed**, and flushed at exit.
- `seq_signature` bits (latched): bit 0 credential access then connect, bit 1 shell then connect, bit 2 connect then RWX/anon-exec/cross-process write.
- `flags` bit 0 = `bytes_sent_kib` is **measured** (the sensor ran `KB_BYTES_SENT=1`). Otherwise `0` means *no data*, not *sent nothing*.
- `kbd` joins the latest counters into the next `process_state` event and derives `telemetry_gap` from `dropped_events` ([Feature Schema](Feature-Schema)).

### Variable frames (6, 7, 8)

```
msg 6/7:  hdr | uint32 count | char path[64] × count        (NUL-padded, zero-filled)
msg 8:    hdr | uint32 count | entry × count,   entry = path[64] + uint8 identity_tier (0 path, 1 hash) + uint8 expected_sha256[32]   = 97 B
```

## Connect-time handshake (order matters)

On every new sensor connection, `ipc.Listener` runs `pushConnectTimeFrames` over `kbct.sock`:

1. **Rules** (msg 3) first.
2. **Sensitive paths** (msg 6) second.
3. CWP workloads (msg 8) as configured.

The sensor's handshake reads rules first and only the second read has a stash-based fallback for "the wrong frame arrived here", so sending rules second would corrupt later framing. Connect-time reads use a 2 s `SO_RCVTIMEO` so a push that never arrives fails fast into the compiled-in defaults instead of hanging start-up. The sensor reconnects automatically on the next event and ignores `SIGPIPE`.

## Versioning and compatibility

| Change | Rule |
|---|---|
| Add a new `msg_type` | **Additive.** `KB_WIRE_VERSION` stays 3; older receivers ignore unknown types (this is how msgs 10 and 11 were added) |
| Change a struct layout or field meaning | Bump `KB_WIRE_VERSION` on **both** sides, update the layout comment with the real `sizeof()`, update `wire_test.go`, add a round-trip test |
| Expected size per `(msg_type, version)` | Assert it and log loudly on mismatch |

**History worth remembering.** `ProcessState` was once documented and implemented as 130 bytes when the verified size is 128. Always derive sizes from `sizeof()` on the C struct, never by hand-counting from prose.

## Related

[Event Contract](Event-Contract) · [Feature Schema](Feature-Schema) · [Contributing](Contributing#wire-and-contract-changes) · [Sockets and Boot Sequence](Sockets-And-Boot-Sequence) · [kb-core](kb-core) · [kb-control-plane](kb-control-plane)
