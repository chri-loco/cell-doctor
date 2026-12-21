# Cell Doctor

**Agentic fault diagnosis for industrial robots, with human-approved actions.**

> Status: early design. No working code yet.

Sensor telemetry from industrial robots → PyTorch models detect and classify anomalies → an LLM agent investigates ambiguous cases, runs diagnostic tests, weighs plant context and proposes a corrective action → the action is executed (in simulation) **only after a human approves it**, then verified.

## The question this project has to answer

> "If the dataset already contains the fault label, what does the agent add?"

A classifier plus a lookup table (fault → standard fix) is cheaper, faster and more reliable than an agent at recognising known faults. That is the **baseline**. Cell Doctor must beat it, or honestly report where it doesn't.

The agent is only meant to help where the label does not give the answer:

- **Ambiguity**: the classifier is split between causes → choose and run a diagnostic test that separates them.
- **Unknown faults**: the pattern is out-of-distribution → say "unknown" and investigate instead of forcing a label.
- **Context**: same fault, different correct action depending on deadlines, spare parts, maintenance history.
- **Verification**: check the anomaly is gone after the action, otherwise try the next hypothesis or escalate.

## Planned architecture

```
FactoryNet replay / MuJoCo sim
        │
        ▼
ML service (PyTorch): residual model → anomaly score → fault classifier + OOD score
        │
        ▼
Triage → LLM agent (LangGraph): investigate → hypothesise → test → decide
        │  ActionProposal (structured)
        ▼
Deterministic safety gate → human approval → executor (sim only) → verifier
        │
        ▼
Audit log + OpenTelemetry traces
```

- The agent **never sends commands**: it only emits structured proposals.
- A deterministic safety gate (whitelist, bounds, preconditions) runs before any approval.
- Actions run only in simulation, with a signed, single-use approval token.

## Evaluation

Two tracks, never pooled:

| Track | Data | Systems compared |
|---|---|---|
| A: offline | Real robot telemetry (FactoryNet) | Baseline, LLM report only, read-only agent |
| B: closed loop | MuJoCo simulation with injected faults | All of the above + full agent with tests and verification |

Hand-written scenarios (clear faults, ambiguous faults, unknown faults, context-dependent decisions, false alarms, actions that don't fix the problem), repeated runs, confidence intervals and a per-scenario results table.

## Data

- [FactoryNet](https://github.com/Forgis-Labs/FactoryNet) ([paper](https://arxiv.org/abs/2605.09081), [data](https://huggingface.co/datasets/factorynet/factorynet)), licensed **CC BY-NC-SA 4.0**. The data is not redistributed here; download scripts only.
- Plant context (production schedule, spare parts, maintenance log, operator notes) is **synthetic** and labelled as such.

## Non-goals

- No reinforcement learning, no robot control policies.
- The LLM never computes physics or sends raw commands.
- No claim of production-grade safety certification: the safety layer is a design demonstration.

## Repository layout

```
scripts/    data download and preprocessing
ml/         datasets, residual model, classifier, conformal calibration
sim/        MuJoCo environment, fault injection, diagnostic routines
services/   replay streamer, ML API, executor
agent/      LangGraph agent, tools, MCP server, schemas
safety/     policy and deterministic gate
context/    synthetic plant context and manuals
ui/         approval console
evals/      scenarios, eval runner, statistics
docs/       architecture, safety, results
```
