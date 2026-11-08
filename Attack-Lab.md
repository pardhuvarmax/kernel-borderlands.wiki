# Attack Lab

A scenario runner that produces the **labelled, sensor-derived corpus** every learned policy and evaluation depends on. Code: `scripts/attack-lab/`; corpora: `datasets/attack-lab/`; README: `scripts/attack-lab/README.md`.

> **Run only on an isolated lab VM.** It performs simulated attack *behaviour* (credential reads, privilege transitions, cross-process memory writes, beaconing, RWX memory). All network targets are loopback (`127.0.0.0/8`, enforced and tested), all files live in a per-run scratch directory, and there is **no exploit code**. `runner.py` will not start without `--ack-isolated` and refuses to run as root.

## Files

| File | Role |
|---|---|
| `payloads.py` | the scenarios; each runs as the root of its own process tree and logs a ground-truth timeline |
| `runner.py` | runs executions one at a time, records `kbd`'s event feed, writes the corpus |
| `capture.py` | `StreamEvents` → JSONL; stream disconnects become `{"gap":true}` markers |
| `labeling.py` | attributes events to executions (pid + time window); leakage-safe splits |
| `batch.py` | unattended, time-boxed capture window with guaranteed restore |
| `export.py`, `build_training_table.py` | per-run tables and the merged leak-free `features.parquet` / `labels.parquet` |
| `baselines.py`, `train_baselines.py` | descriptive baselines, train-only tuning, test opened once |
| `analyze.py`, `tree_oracle.py` | analysis helpers |
| `lidds_runner.py` | real-exploit scenarios from LID-DS 2021 (separate GPL-3.0 checkout) |
| `containment_demo.py` | older single-process demo, not part of the corpus pipeline |

## Scenarios (`runner.py --list`)

| Kind | Scenarios |
|---|---|
| Attacks | `credential_access`, `privilege_escalation`, `process_injection`, `network_c2`, `memory_exploit`, `evasion_slow`, `exfil_staging`, `credential_dump` |
| Benign | `benign_compile`, `benign_database`, `benign_web`, `benign_admin`, `benign_idle`, `benign_backup_etc`, `benign_credential_audit`, **`benign_admin_privileged`** (hard negatives: `sudo tar` of `/etc`, `sudo systemctl status`) |

**Matched pairs** stop a model separating by process *name*: the same tool differs only in context (`sudo tar` full-`/etc` backup vs staging only the secrets; counts-only `/etc/shadow` audit vs `cat` + connect to 4444).

**Real-byte scenarios** (`--scenarios real_bytes`): the originals only `connect_ex()` to loopback and send nothing, so a byte counter could not tell them from silence. Seven scenarios now move real bytes to a loopback sink, in matched pairs (`exfil_small_real` vs `benign_telemetry_small`, `exfil_slow_real`, `exfil_bulk_real` vs `benign_backup_bulk`, `c2_beacon_real` vs `benign_heartbeat_real`).

**Destination mix** (so `known_destinations` is informative instead of leaking the label): `exfil_via_known_host_real` (attack to a LISTED host), `benign_backup_remote`, `benign_credential_report`, `benign_backup_new_host`, `benign_telemetry_new_host`, and for the beacon pair `c2_beacon_via_known_host_real` vs `benign_heartbeat_new_host`. Groups: `all`, `legacy` (the first 18, comparable with early corpora), `real_bytes`, `v2` (12 scenarios, about 25 min per seed), `dest_mix` (5).

## Running a capture

1. Put `kbd` in **observe-only** so containment cannot truncate attacks (the runner refuses otherwise):
   ```bash
   sudo systemctl edit kbd      # [Service] Environment=KB_OBSERVE_ONLY=1
   sudo systemctl restart kbd
   ```
   `kbd` still scores, alerts and audits; automatic actions become `OBSERVE_ONLY_WOULD_*` entries. Operator/agent containment still works. **Remove the override afterwards.**
2. Run as an ordinary user who can open `kba.sock` (group `kb`). The sensor must run with `KB_SENSOR_EXIT_STATE=all` and `KB_BYTES_SENT=1` (the runner guards on both and records them in the manifest):
   ```bash
   python3 runner.py --ack-isolated --scenarios all --repeats 5 --seed 1 --out corpus
   ```
   `--list` and `--dry-run` show the plan; `--allow-containment` records with containment on (labelled).
3. Or use **`batch.py`** on the VM for an unattended window: it checks preconditions (checker hold, no leftover drop-ins, `kbd`/`kb-sensor` active), backs up `policy.yaml`, applies window-only settings, runs one `runner.py` per seed that fits in `--max-minutes`, and **always restores** (also on error), verifying afterwards. Capture the `legacy` group with `--known-hosts ""`.

> **Shared VM etiquette.** The lab VM can be shared by several people or sessions. Announce a capture window, replace `kbd`/`kbd_sensor` only with the owner's agreement, verify afterwards that drop-ins are gone, `kb-checker` is still down and the network posture (host-only) is unchanged. Never enable observe-only without the operator's go-ahead.

## Output (`<out>/<run_id>/`)

| File | Content |
|---|---|
| `events.jsonl` | telemetry, no labels |
| `labels.jsonl` | one record per execution: scenario, family, kind, root pid, all pids, wall-clock window, first malicious action, and `kbd_audit` |
| `actions/<id>.jsonl` | payload timeline |
| `manifest.json` | host, kernel, package version, feature schema, seed, `containment_active`, `kbd` stats before/after |

## Rules for using the data

- Labels are targets and metrics only, never features.
- Split by **execution**, hold out whole **families**.
- Gaps and `stream_gaps` are missing telemetry, not quiet behaviour.
- Execution order is seed-shuffled so scenario does not correlate with time.
- Unattributed events during a run are **background** (real noise a deployed policy must ignore), labelled benign.

## Corpora so far

17 runs from `20261031T183320` to `20261107T232321` (see `datasets/attack-lab/README.md`). Only compact tables (Parquet, small CSVs, reports) are committed; raw `events.csv` and `.xlsx` stay local and regenerate via `export.py`. Pooled results: [Evaluation Results](Evaluation-Results).

## Real exploits: LID-DS 2021

`lidds_runner.py` runs LID-DS's 15 scenarios (real vulnerable services, normal traffic and exploits, each in Docker), in `normal` (benign) and `exploit` (attack) modes so every exploit has false-positive runs on the same service. Victim pids are the victim container's processes only. Keep the LID-DS checkout separate (GPL-3.0, never copy into this repo).

| Status | Detail |
|---|---|
| Builds | 13 of 15 scenarios build |
| Blocked | `Bruteforce_CWE-307` and `CVE-2014-0160` (Heartbleed): both need `ubuntu:13.04`, which Docker Hub no longer serves; Bruteforce also fails in a vendored Metasploit `bundle install` |
| Runs | no real exploit capture yet |
| Gotcha | `build_images.sh` calls helper scripts with the **system** `python3`; the dependencies live in the checkout's `venv37`. Missing-directory build failures usually mean the helper crashed on `ModuleNotFoundError` (the script has no `set -e`) |
| Substitutions | Chrome → Chromium; ZipSlip's discontinued Wikimedia dump replaced by a synthetic generator. State these in any write-up |

Setup details: `docs/development/attack-lab-lidds-setup.md`. CVE reproduction scoping: `docs/development/attack-lab-cve-repro/`.

## Tests

```bash
python -m pytest scripts/attack-lab/tests      # no root, no gRPC needed
```

## Related

[Evaluation Results](Evaluation-Results) · [Learned Policies](Learned-Policies) · [Feature Schema](Feature-Schema) · [Operations Runbook](Operations-Runbook#observe-only-mode)
