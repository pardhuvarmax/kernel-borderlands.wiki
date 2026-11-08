# Exfiltration and Beacon Detection

Slow exfiltration and C2 beaconing rarely trip event-level rules, because each connection looks ordinary. `kbd` therefore runs a statistical detector **out-of-band in Go**, deliberately not in Ring 0, so it adds no CPU overhead to the sensor. Code: `kb-control-plane/internal/detection/exfil.go`. Design: `docs/development/control-aads/dev-exfiltration-detection.md`.

## Input

The sensor forwards one **`net_flow`** sample (wire msg type 9, 24 bytes: pid, destination IPv4, port, timestamp) for every `connect()` ([Wire Protocol](Wire-Protocol)). It carries **no byte count**, so volume is approximated by connection frequency.

State is kept per `(pid, destination, port)` as a sliding window of up to 100 inter-connect intervals.

## Two signals

### 1. Timing entropy (regularity)

Shannon entropy of the intervals between a flow's connects, binned `[0-1, 1-5, 5-10, 10-30, >30]` seconds (maximum `log2(5) = 2.32` bits). **Low entropy means a regular timer loop, i.e. a beacon.**

| Constant | Value |
|---|---|
| Entropy threshold | `1.2` (`DefaultEntropyThreshold`) |
| Minimum samples before judging | `10` intervals. Fewer means *unprofiled*, reported as the sentinel `3.0` |
| Window cap | 100 intervals |

### 2. CUSUM (drift in connection rate)

A cumulative-sum test over **connections per 60 s bucket**, catching a persistent shift in rate that stays under any single-sample spike threshold.

```
S_0 = 0
S_t = max(0, S_{t-1} + (x_t − μ0) − k)        flag when S_t > H
```

| Constant | Value |
|---|---|
| Bucket width | 60 s |
| `k` | σ/2 (`DefaultCUSUMSigmaK = 0.5`) |
| Threshold `H` | 5σ (`DefaultCUSUMThresholdMul = 5.0`) |
| Baseline | needs at least 5 bucket samples (Welford running variance) |

Because of the 5-minute-style baseline requirement, `kbd`'s **Beacon alert cannot fire on a short burst**, which is exactly why short lab beacons were silent (below).

> **Docs vs code.** The specification (§8.A) describes entropy over *packet sizes* with a 6.8-bit threshold. The shipped detector measures entropy over **connection intervals** (threshold 1.2) and runs CUSUM over **connection frequency**, because the wire carries no payload sizes. The detector's own doc comment states this fidelity limit. Real byte volume arrives separately via `bytes_sent_kib` ([Feature Schema](Feature-Schema)).

## What happens on a hit

- A **beacon alert** is raised and audited.
- Automatic containment is **opt-in per process name**: `auto_namespace_on_exfil_beacon: true` in `policy.yaml` applies NAMESPACE containment. It is off by default because a statistical timing heuristic has real false-positive risk, the same posture as `auto_terminate`.
- Under `KB_OBSERVE_ONLY=1` the action becomes an `OBSERVE_ONLY_WOULD_*` audit entry.

## The schema-v7 `timing_entropy` feature

The regularity signal is also exported **as a model feature** (`timing_entropy`, schema v7). Unlike the alert, it needs only 10 intervals and no CUSUM baseline, so it *can* react to a short burst. Default/missing value is `3.0`, which reads as "not beacon-like" and also means "no data". Details: [Feature Schema](Feature-Schema).

## What the lab found

On the attack-lab beacon pairs (20 check-ins about a second apart versus a benign heartbeat at the same cadence, size and ports), `kbd`'s own beacon alert **stayed silent** on the lab beacons, and no current feature cleanly separates a scripted beacon from a benign heartbeat. The `timing_entropy` addition was built to test exactly this and is documented, with its limits, in [Evaluation Results](Evaluation-Results). Treat beacon detection as **partial**.

## Tuning

| Goal | Knob |
|---|---|
| Fewer false positives | keep `auto_namespace_on_exfil_beacon` off; allowlist verified system binaries |
| Make a trusted backup host less alarming as a *feature* | list it in `known_destinations` (an input feature only, never suppresses containment) |
| Test safely | run `KB_OBSERVE_ONLY=1` and read the `OBSERVE_ONLY_WOULD_*` entries |

## Related

[Zone Model and Scoring](Zone-Model-And-Scoring) · [Feature Schema](Feature-Schema) · [Attack Lab](Attack-Lab) · [Configuration Reference](Configuration-Reference)
