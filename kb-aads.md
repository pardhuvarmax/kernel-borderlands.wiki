# kb-aads: Autonomous Agentic Defense System

**Language:** Python (Ray) · **Lead:** Karthik · **Collaborator:** Pardhu Varma (ML and systems). **Optional and strictly advisory.** README: `kb-aads/README.md`; development docs: `docs/development/control-aads/`.

> **No agent recommendation is enforced on its own word.** `kbd` checks the agent's identity, its own CPM/CWP gates and a 0.85 confidence bar for TERMINATE, and the sensor must acknowledge. Disable AADS entirely and deterministic enforcement keeps running.

## Live decision path

```mermaid
flowchart LR
    K["kbd StreamEvents (kba.sock)"] --> I["IngestAgent"]
    I --> P["Patroller"]
    P -->|"score crosses suspicious threshold"| H["Hunter"]
    H -->|"opens one case per PID"| J["Judge"]
    J --> Ju["Jury (5, fresh per round)"]
    Ju --> E["Executor"]
    E -->|"SubmitAgentDecision, staged"| D["kbd"]
```

Every queue is bounded, so an alert flood **sheds load instead of blocking**. All five agent classes are Ray actors; messaging is native Ray actor calls (ZeroMQ and Kafka were dropped). Ray runs in **local single-node mode** in the shipped configuration: no network surface.

## Roles

| Agent | Job | Model |
|---|---|---|
| **Patroller** | tracks the latest score per PID; escalates to a Hunter past its own threshold (40, separate from `policy.yaml`) | rule-based |
| **Hunter** | re-reads the PID's current state from `kbd`, derives a confidence, opens one case per PID with a cooldown | rule-based today |
| **Judge** | takes a Hunter's case, spawns a fresh five-member Jury, 10 s deadline; pure orchestration | none |
| **Jury** | each juror votes; a weighted quorum decides | confidence threshold today; trained PPO vote is **off** |
| **Executor** | carries the verdict to `kbd` as staged `SubmitAgentDecision` calls, one level at a time, stopping at the first refusal | none |
| **Healer** | decides restore or keep-contained once a score has decayed well below the floor; defaults to **keep** | rule-based |
| **Containment militia** | a squad lead runs CGROUP → SECCOMP → NAMESPACE → TERMINATE one stage at a time, so stages never race on one PID | rule-based |
| **Signal relay** | long-lived router for named agent pools | built and tested; **not yet wired into the live path** |

Agent lifecycle: `NEW → PROFILING → BASELINE → MONITOR → CONTAINED → TERMINATED`. Consensus decisions (process or agent termination, threat escalation, role redistribution) use weighted M-of-N voting with timeouts and an audit trail.

## Learned policies

PPO policies are trained with Ray RLlib (`marl/train_containment.py`, `train_jury.py`) but stay **off on the live path** (`use_learned: false`) until retrained on sensor-derived features. See [Learned Policies](Learned-Policies) and [Feature Schema](Feature-Schema). The rest of the swarm uses no model.

## Layout

```
kb-aads/
├── agents/        base_agent, ingest, patroller, hunter, healer, containment, militia, executor, signal_relay
├── consensus/jje.py        Judge / Jury / Executor
├── pipeline/flow.py        Ray-free core of the live path (testable as plain Python)
├── swarm/                  orchestrator, registry
├── marl/                   env.py, training scripts, checkpoints, Colab notes
├── features/schema.py      the feature contract
├── comms/                  gRPC-over-UDS client + generated stubs
├── api/status_server.py    status API (default 127.0.0.1:8601) for the dashboard
├── demo/  tests/  main.py
```

## Run and test

```bash
cd kb-aads && python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py                      # needs kbd up (kba.sock)
pytest                              # tests do not need root; Ray tests need a Ray-capable Python
```

Python 3.11+. Ray wheels may not exist for the newest interpreter; use a supported version. In packages the swarm launches via `kbagents.service` (installed, **not enabled by default**). Swarm composition: `agents.yaml` ([Configuration Reference](Configuration-Reference)).

## Known limits

- Hunter/Healer are rule-based; the LLM-assisted Hunter and RL Jury/Healer/Containment in `aads-intelligence-roadmap.md` are roadmap, not shipped.
- Shared mutable swarm state (a `SwarmMemory` actor) is a proposal (`ray-shared-mutable-state.md`).
- Multi-node Ray with mTLS is explicitly deferred.
- `kbd` trusts agent identity only as an allowlisted string, not cryptographically ([Security Model](Security-Model)).

## Related

[Architecture](Architecture) · [API Reference](API-Reference) · [Containment Model](Containment-Model) · [Research and Roadmap](Research-And-Roadmap)
