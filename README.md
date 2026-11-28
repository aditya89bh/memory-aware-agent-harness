# memory-aware-agent-harness

[![CI](https://github.com/aditya89bh/memory-aware-agent-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/aditya89bh/memory-aware-agent-harness/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue)
![License](https://img.shields.io/badge/license-Apache--2.0-green)
![Status](https://img.shields.io/badge/status-alpha-orange)

A modular, single-agent execution harness in Python where **memory participates in execution decisions** instead of living off to the side as a retrieval service.

Most agent frameworks treat memory as a vector store you query before calling the model. This harness puts memory *inside* the run lifecycle: every step retrieves, compiles context, decides, acts, extracts candidate memories, commits them under policy, and checkpoints, all against durable, auditable storage.

## Why

Agents that run for more than a few steps need more than a prompt and a vector DB. They need to:

- **Survive crashes**: resume from a verified checkpoint, not start over.
- **Not repeat side effects**: a tool call that already ran should not run again on replay.
- **Stay in budget**: hard ceilings on steps, tokens, and wall-clock time.
- **Keep memory honest**: isolate tenants, expire what should expire, and forget verifiably.
- **Explain themselves**: every phase transition is a sequenced, persisted trace event.

## What works today

| Area | Status |
|---|---|
| Bounded run loop with `RunFSM` / `StepFSM` and legal-transition checks | ✅ |
| 8-phase step lifecycle (retrieve → compile context → decide → tool → extract → commit → checkpoint → result) | ✅ |
| Step, token, and wall-clock budget guards | ✅ |
| Cooperative cancellation at every phase boundary | ✅ |
| Durable SQLite (WAL) storage for runs, steps, tools, memories, checkpoints, traces | ✅ |
| Four memory kinds (working, episodic, semantic, procedural) in one table, namespace-isolated | ✅ |
| Multi-signal scored memory retrieval feeding the context compiler | ✅ |
| SHA-256-verified checkpoints with anti-resurrection on restore | ✅ |
| Orphaned-run recovery and tool idempotency on crash | ✅ |
| Fail-closed secret/PII scrubbing before anything is persisted | ✅ |
| Tombstoning, TTL expiry, forward-only schema migrations | ✅ |
| CLI for running demos and inspecting / querying a database | ✅ |
| Candidate quarantine, consolidation, verifiable forgetting | 🔜 Phase 4 |
| Checkpoint branching, deterministic replay | 🔜 Phases 6–8 |
| Real LLM provider adapters | 🔜 (bring your own `ModelPort` today) |

The test suite covers unit, integration, failure, multi-process concurrency, and packaging, and enforces **≥85% branch coverage** (currently ~90%). CI runs on Linux and macOS across Python 3.11–3.13 with strict `mypy` and `ruff`.

## Quickstart

```bash
git clone https://github.com/aditya89bh/memory-aware-agent-harness.git
cd memory-aware-agent-harness
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

Run an offline demo (no API keys needed, as it uses a deterministic fake model):

```bash
memory-agent --scenario tool -v
```

```
[*] RUN_STARTED: run_id=run_80fd3750a3d0 task='Calculate 21 multiplied by 2 using tool'
[*] STEP_STARTED: step_id=step_run_80fd3750a3d0_1_... seq=1
    -> Phase: retrieving
    -> Phase: compiling_context
    ...
[*] RUN_TERMINATED: status=completed steps=2 tokens=105
============================================================
Status:            COMPLETED
Steps Executed:    2
Final Output:      Calculation complete: 21 * 2 = 42.
```

Other scenarios: `--scenario simple`, `--scenario budget` (watch the budget guard stop a runaway loop). Add `--json` for machine-readable output.

### Crash-and-resume demo

This runs an agent in one process, kills the connection, then resumes in a **second process** from the verified checkpoint:

```bash
python examples/offline_persistence_demo.py --db-path demo.db
```

Then inspect what was persisted:

```bash
memory-agent inspect-db demo.db
memory-agent query-memories demo.db --namespace demo_tenant
```

Other CLI commands: `tombstone-memory`, `recover-runs`. Run `memory-agent <command> --help` for details.

## Using it from Python

```python
from memory_aware_agent_harness.contracts import (
    ModelDecision, ModelFinishReason, NamespaceId, RunBudgets, StepId, TokenUsage,
)
from memory_aware_agent_harness.runtime.adapters import FakeModelAdapter
from memory_aware_agent_harness.runtime.runner import AgentRuntime
from memory_aware_agent_harness.storage.adapter import SQLiteStorageAdapter

# A deterministic stand-in for a real model: returns one queued decision.
model = FakeModelAdapter(responses=[
    ModelDecision(
        decision_id="dec_1",
        step_id=StepId("step_0"),
        finish_reason=ModelFinishReason.STOP,
        content="Hello from the harness.",
        token_usage=TokenUsage(prompt_tokens=10, completion_tokens=5, total_tokens=15),
    )
])

with SQLiteStorageAdapter("agent.db") as storage:
    runtime = AgentRuntime(
        model=model,
        storage=storage,
        memory_store=storage,
        budgets=RunBudgets(max_steps=5, max_tokens=1000, max_time_seconds=60.0),
    )
    result = runtime.run("Say hello", namespace_id=NamespaceId("my_tenant"))
    print(result.status, result.final_output)  # completed Hello from the harness.
```

To plug in a real model, implement the `ModelPort` protocol from `contracts.py`. Tools implement `ToolProtocol` and declare their side-effect type, which the runtime uses to decide what is safe to replay.

## Project layout

```
src/memory_aware_agent_harness/
├── contracts.py      # Typed, immutable public contracts and protocols (ModelPort, ToolProtocol, ...)
├── validation.py     # Pydantic v2 validation at untrusted boundaries
├── cli.py            # `memory-agent` command
├── runtime/          # AgentRuntime, FSMs, budget guards, cancellation, recovery, events
└── storage/          # SQLite WAL adapter, repos, migrations, scoring, security scrubbing
examples/             # Runnable demos
tests/                # unit / integration / failure / concurrency / packaging
docs/                 # ADRs, security model, phase reports
```

## Roadmap

Development follows a 13-phase plan. Phases 0–2 (foundation, core runtime, storage) are complete. Next up is **Phase 3: retrieval ranking and the budgeted context compiler**. See [ROADMAP.md](ROADMAP.md) for the full plan.

## Documentation

- [SPEC.md](SPEC.md): functional specification and requirements
- [ARCHITECTURE.md](ARCHITECTURE.md): architecture, public API contracts, SQLite schema
- [ROADMAP.md](ROADMAP.md): the 13-phase development plan
- [docs/adr/](docs/adr/): Architecture Decision Records
- [docs/security.md](docs/security.md): threat model and untrusted boundaries
- [docs/phase_1_report.md](docs/phase_1_report.md): Phase 1 verification report

## Development

```bash
ruff check . && ruff format --check .
mypy src tests
pytest
```

## License

[Apache-2.0](LICENSE)
