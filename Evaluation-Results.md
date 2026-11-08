# Evaluation Results

What has been measured, how, and what it does not show. Everything comes from the repository's own runs. **The attack-lab numbers are descriptive: one lab VM, loopback-only traffic, scripted scenarios.** They are not a claim about real-world detection rates.

## 1. Run-time overhead

Medians of five alternating runs with every sensor program loaded. Intel Core Ultra 9 275HX, Linux 7.2.11, commit `450ff3e`. **A re-run on the current build is pending** (the sensor has gained hooks since).

| Operation | Without KB | With KB | Change |
|---|---|---|---|
| Null system call | 67 ns | 105 ns | **+38 ns** |
| open / close | 425 ns | 624 ns | +199 ns |
| socket connect | 1,380 ns | 1,670 ns | +290 ns |
| mmap / mprotect | 959 ns | 1,109 ns | +150 ns |
| fork + exec | 225.4 µs | 251.7 µs | +26 µs |
| Parallel compile (`make -j4`) | 1.007 s | 1.010 s | **+0.4%** |
| `sysbench cpu` | 15,588 /s | 15,473 /s | −0.7% |

Resident memory: about 28 MB for `kbd` and 12 MB for the sensor. (An older "2.8% overhead, target met" claim was unmeasured and was removed.)

## 2. Detection speed

Median **3 ms** from the first malicious action to the zone change in lab run `20261101T225841`.

## 3. Baselines on the pooled attack-lab table

Latest report: `datasets/attack-lab/baselines_pooled_12runs.txt` (12 pooled runs, **840 executions**, 2,376,728 `process_state` rows; schema v7 with `timing_entropy`). Thresholds chosen on the **train** split so ≤ 0.1% of train benign+background rows flag; the **test split (178 attack, 194 benign executions) was opened once.** 95% Wilson intervals are in the report.

| System | Attacks flagged | Benign flagged |
|---|---|---|
| Rules at ≥ SUSPICIOUS | 140 / 178 | 90 / 194 |
| Rules at ≥ BORDERLANDS (the automatic-containment trigger) | 18 / 178 | **0 / 194** |
| Logistic regression (v1) | 144 / 178 | 118 / 194 |
| Gradient-boosted tree (v1) | 166 / 178 | 120 / 194 |
| Gradient-boosted tree (all features) | 169 / 178 | 101 / 194 |
| Gradient-boosted tree, no zone/score (all features) | 167 / 178 | 103 / 194 |

Earlier published snapshot (four pooled runs, 72 attack / 80 benign): rules at SUSPICIOUS 58/72 and 40/80, at BORDERLANDS 10/72 and 0/80. The conclusions have been stable as the table grew.

## 4. What holds up

- **BORDERLANDS raised no benign alarms** on the test split (0/194, previously 0/80). Automatic containment therefore did not hit a benign execution in these runs.
- Process injection and the memory exploit reach BORDERLANDS reliably (5 of 5 in the earlier snapshot).
- Detection is fast (above).
- Credential access, privilege escalation, process injection, `evasion_slow`, and the secret-staging exfiltration scenarios are flagged at SUSPICIOUS by the rules.

## 5. What does not hold up yet

- **SUSPICIOUS flags about half of the benign lookalikes** (90/194). Benign work that touches the same files and privileges as the attacks (`sudo tar` of `/etc`, counts-only credential audits, remote backups) is flagged in every scenario by rules *and* models.
- **The scripted C2 beacon is not detected by the rules** (`c2_beacon_real` 0/12, `network_c2` 0/12) and no current feature cleanly separates it from a benign heartbeat. Models get partial recall at the cost of false alarms on the matching benign heartbeat.
- Process-tree evidence, byte counts, destination identity and, so far, `timing_entropy` **did not improve separation** enough to change these conclusions.
- Held-out *family* generalisation (leave-one-family-out) is weak for C2: 0/12 to 12/18 depending on model.
- Models share the sensor's features with the rules; models trained here are not independent evidence.

## 6. Caveats to carry into any citation

1. Tiny *n* per scenario; read the intervals.
2. Loopback-only traffic, scripted payloads, one VM and kernel.
3. Behaviour-rule flags changed live detection after the first corpora (the B1 evidence-flag work), so older corpora predate it.
4. Feature columns a run never emitted hold schema defaults ("no data").
5. Real-exploit (LID-DS) captures have **not** been run yet: only image builds (13 of 15 scenarios) and the scripted runner.
6. Legacy RL accuracy figures are invalid as live evidence ([Learned Policies](Learned-Policies)).

## 7. Reproducing

```bash
# on an isolated VM, kbd in observe-only for the window:
python3 scripts/attack-lab/runner.py --ack-isolated --scenarios all --repeats 5 --seed 1 --out corpus
python3 scripts/attack-lab/build_training_table.py        # merge runs, leak-free
python3 scripts/attack-lab/train_baselines.py             # report, test split opened once
```
Details and safety rules: [Attack Lab](Attack-Lab).

## Related

[Zone Model and Scoring](Zone-Model-And-Scoring) · [Learned Policies](Learned-Policies) · [Research and Roadmap](Research-And-Roadmap)
