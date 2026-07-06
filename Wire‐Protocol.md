<html><head></head><body><h1>Wire Protocol — <code>kbd_sensor</code> → <code>kbd</code> daemon</h1>
<p>Local IPC transport between the native <code>kb-core</code> runtime (<code>kbd_sensor</code> / <code>kb_bridge.c</code>) and the Go Control Plane (<code>kb-control-plane/internal/ipc</code>), over a Unix Domain Socket.</p>
<ul>
<li><strong>Socket path:</strong> <code>/var/run/kbd.sock</code></li>
<li><strong>Transport:</strong> <code>AF_UNIX</code>, <code>SOCK_STREAM</code>, local host only — zero network exposure</li>
<li><strong>Endianness:</strong> little-endian throughout</li>
<li><strong>Current version:</strong> <code>KB_WIRE_VERSION = 3</code></li>
</ul>
<h2>Framing</h2>
<pre><code>[4-byte LE uint32 length][payload of exactly that length]
</code></pre>
<p>The length prefix covers the payload only, <strong>not</strong> itself. Every payload begins with a 4-byte header:</p>
<pre><code>uint16 magic   = 0x4B42   ("KB")
uint8  version             (currently 3 — reject on mismatch)
uint8  msg_type
</code></pre>
<p><code>Reader.ReadLoop()</code> (<code>internal/ipc/wire.go</code>) rejects frames with the wrong magic (silently skips — "not a KB frame") and hard-fails the connection on a version mismatch.</p>
<h2>Message Types</h2>
<h3><code>msg_type = 1</code> — ProcessState</h3>
<p>Sent roughly every 20 events per PID (<code>KB_STATE_SYNC_EVERY_N</code>), and always on zone change. <strong>128 bytes total, packed, little-endian:</strong></p>
<pre><code>uint16 magic
uint8  version
uint8  msg_type = 1
uint32 pid
uint32 ppid
uint32 uid
char   comm[16]
uint64 start_time_ns
uint64 last_updated_ns
double dim_score[6]              // process, syscall, privilege, file, network, memory
double composite_score
double ema_score
double syscall_entropy_lifetime  // advisory only — do NOT use for zone decisions
uint32 zone                      // 0=SAFE 1=SUSPICIOUS 2=BORDERLANDS
uint32 event_count
</code></pre>
<p>Size accounting: <code>4 (hdr) + 4+4+4 (pid/ppid/uid) + 16 (comm) + 8+8 (timestamps) + 6*8 (dims) + 8+8+8 (composite/ema/entropy) + 4+4 (zone/count) = 128 bytes</code>.</p>
<blockquote>
<p>⚠️ <strong>Note:</strong> If you're implementing a decoder, derive the expected size from the actual C struct via <code>sizeof()</code>, never by hand-counting a doc.</p>
</blockquote>
<h3><code>msg_type = 2</code> — ZoneTransition</h3>
<p>Sent on every zone change. <strong>40 bytes total, packed, little-endian:</strong></p>
<pre><code>uint16 magic
uint8  version
uint8  msg_type = 2
uint32 pid
uint64 start_time_ns   // PID-reuse guard — MUST verify before enforcing
uint32 from_zone
uint32 to_zone
double score
uint64 ts_ns
</code></pre>
<p>Size accounting: <code>4 (hdr) + 4 (pid) + 8 (start_time_ns) + 4+4 (from/to) + 8 (score) + 8 (ts) = 40 bytes</code>.</p>
<p><code>start_time_ns</code> was added in wire v3 specifically as a <strong>PID-reuse guard</strong>: enforcement must call <code>store.VerifyStartTime(pid, start_time_ns)</code> before applying containment or SIGKILL. If it returns false, enforcement is skipped and the skip is logged — see [[Zone Model And Scoring]].</p>
<h2>Dimension Index Map</h2>

Index | Name | Weight
-- | -- | --
0 | KB_DIM_PROCESS | 0.20
1 | KB_DIM_SYSCALL | 0.25
2 | KB_DIM_PRIVILEGE | 0.20
3 | KB_DIM_FILE | 0.10
4 | KB_DIM_NETWORK | 0.10
5 | KB_DIM_MEMORY | 0.15


<h2>Planned Evolution</h2>
<p>Per <code>kb-core/userspace/bridge/readme.md</code>, the hand-packed struct format is an intentional stopgap ("STOPGAP WIRE FORMAT: kb_ipc.proto doesn't exist yet"). Planned direction: real Protocol Buffers serialization, versioned schemas, event batching, backpressure, and authenticated/secured transport — without changing the calling convention in <code>kbd_sensor.c</code>.</p>
<p>See also: [[Event Contract]] for the higher-level <code>event_type</code> contract between <code>kb-core</code> and <code>kb-control-plane</code>, and [[Zone Model And Scoring]] for how these fields feed enforcement.</p></body></html>