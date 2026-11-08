# Learned Policies

The AADS swarm contains PPO (Ray RLlib) policies for the Jury and Containment roles. They are **trained but disabled on the live path** (`policy.use_learned: false` in `agents.yaml`) because the shipped checkpoints turned out to read the *answer*, not the telemetry. This page explains the defect, the contract that prevents it, and the gates before anything learned may influence containment. Full plan: `docs/development/control-aads/learned-policy-retraining.md`.

## The defect: train–serving skew

The original checkpoints observed `(score, zone, uid_is_root, score_delta, event_type)`. In training, `event_type` was an engineered code **per attack scenario**, derived from the label. `kbd` never emits such a field, so serving supplied `0`.

Measured on the shipped checkpoints with `event_type = 0`: score 92, zone BORDERLANDS, root → **ALLOW / NONE**. The same observation with the scenario code supplied flipped to CONTAIN / level 2. The model was not reading telemetry.

Consequences: the legacy 84.4% overall accuracy and 0.0% under-containment measure the **old offline table only**. They are not evidence of live performance and must not be cited as such. The v1 preprint stays unchanged and v2 will report re-evaluated figures ([Research and Roadmap](Research-And-Roadmap)).

## Rules that now hold

1. Labels (attack, scenario, target level) are **targets and reward inputs only**, never model inputs. `FORBIDDEN` keys raise.
2. **One feature contract** for training, offline evaluation and serving: [Feature Schema](Feature-Schema) (currently v7). Any change bumps the version.
3. A checkpoint serves only if it ships a `feature_schema.json` equal to the serving schema (`gate_checkpoint`). Legacy checkpoints are refused; `KB_ALLOW_LEGACY_POLICY=1` is a research-only override, never for production.
4. **Deterministic containment stays authoritative.** The live path uses the Jury confidence threshold and `pipeline/flow.py:level_for` (TERMINATE only in BORDERLANDS at confidence ≥ 0.85, matching `kbd`).
5. **Hard safety** (CPM/CWP, PID 1, kernel threads, authorisation allowlist, confidence gate) is enforced in `kbd` and the sensor, outside any agent's control or reward.

## Workstreams and status

| Step | Status |
|---|---|
| Feature contract and checkpoint gate | done |
| Sensor-derived features: destination, tree, counters, bytes, timing (schema v2 to v7) | done |
| Attack-lab corpora with ground truth | 17 corpora captured ([Attack Lab](Attack-Lab)) |
| Leak-free pooled training table (`build_training_table.py`) | done |
| Baselines on held-out data (rules, logistic regression, gradient-boosted tree) | done, [Evaluation Results](Evaluation-Results) |
| LID-DS real-exploit captures | in progress (13 of 15 scenarios build) |
| Retrain PPO on sensor-derived features, evaluate through the serving path | **next** |
| Shadow mode (learned policy proposes, deterministic acts), then gate review | next |

## Gates before `use_learned: true`

Evaluated on **independent executions and scenario families**, with confidence intervals and repeated trials, against deterministic and supervised baselines:

- attack recall and missed-containment rate; false-positive rate and legitimate-process disruption
- calibration (reliability, abstention behaviour)
- p50/p95/p99 time to *applied* enforcement
- behaviour under telemetry loss and flood (`telemetry_gap` set, no silent drop)
- no regression of deterministic safety properties
- reproducible model version, schema, training config and report stored with the checkpoint

Agent-role evaluation principle: measure, do not assume. Ablate each agent (with/without Jury, staged vs direct, safety gates) before claiming it earns its complexity.

## Methodology rules used by the lab

- Split by whole **execution**; hold out whole scenario **families**, never by event or window.
- Thresholds and fits chosen on the training split; the **test split is opened once**.
- Treat `{"gap": true}` markers as missing telemetry, not quiet behaviour.
- Rules and models share the same sensor features, so agreement is not independent confirmation.

## Related

[kb-aads](kb-aads) · [Feature Schema](Feature-Schema) · [Attack Lab](Attack-Lab) · [Evaluation Results](Evaluation-Results)
