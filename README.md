# MAIE5221-AgentVerse

A multi-agent collaboration platform. A user states a goal in natural language; the system decomposes it into tasks, dispatches them to agents with different roles, executes and verifies the work, and produces deliverables. All models are served through the DeepSeek API.

## Capabilities

The repository implements the platform end to end: A's orchestration core, B's tools and Docker sandbox, C's profiles and private memory, and D's message bus, CLI, scenario runner and evaluation harness. See [docs/architecture.md](docs/architecture.md) for the consolidated system architecture document (routing and collaboration, memory and evolution, sandbox isolation, tools and evaluation).

- Decomposes a single high-level goal into a task graph with explicit dependencies, where every subtask carries machine-checkable acceptance criteria
- Distributes work across heterogeneous agents: a Planner plans and delegates, Workers execute with tools inside their own sandboxes, and a deterministic verifier checks results against the criteria, sending failing work back with a defect list up to a retry limit
- Lets a Worker request a subtask when it lacks a needed capability; the scheduler inserts and verifies that subtask before the parent resumes
- Pauses to ask the human when it hits ambiguity or a risky operation; when no human is available, a configured policy decides instead and every decision is logged
- Gives each agent its own working directory and private memory. Reflections written after a task are retrieved on later tasks
- Records goal-level and subtask-level completion rates plus execution time automatically, and supports the Mid/Final scenario runner and batch runs over a test set

## Pipeline

```
User goal
  └→ Plan: Planner retrieves past experience, produces a task graph (with acceptance criteria)
       └→ Dispatch: scheduler assigns tasks to agents in dependency order
            └→ Execute: each agent calls tools inside its own sandbox
                 │  search · file read/write · code execution · git
                 ├ Missing capability → request a subtask → scheduler inserts a child node
                 │                    → verified as usual → result returned to requester
                 └→ Structured report (artifact paths · changes · self-assessment · blockers)
                      └→ Verify: deterministic verifier checks the acceptance criteria
                           ├ Fail → returned with a defect list, up to a retry limit
                           └ Pass → artifacts collected
                                └→ Reflect: each agent writes a reflection to its private memory
                                     └→ Feeds the next task
```

Human-readable document deliverables use Markdown and plain text. Code,
configuration and machine-readable evaluation data keep their normal formats.

Project structure and cross-module contracts: [docs/overview.md](docs/overview.md).
System architecture document: [docs/architecture.md](docs/architecture.md).
Mid/Final scenario runner: [docs/mid-test.md](docs/mid-test.md).

- [Usage and B/C/D Integration Guide](docs/usage-and-integration.md)
- [Project Plan (revised)](docs/project-plan.md)
- [Changelog](docs/changelog.md)

## Role A core: local development

The task contracts, planner, serial scheduler, Agent runtime, HITL gates and
artifact handoffs are implemented with shared plan preflight and a configurable
DeepSeek client. Tests cover synthetic model responses and real local adapters;
their results do not establish live-model performance.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
ruff check .
```

Use Python 3.11 or later. Tests use temporary workspaces and mocked model calls;
they require neither API keys nor Docker.

After exporting model credentials, `python -m scripts.live_smoke` runs a real
search/file workflow. `LLM_THINKING` defaults to `disabled`; both the script and
service use `runtime/client.py`. See the [integration guide](docs/usage-and-integration.md)
for a file-only command and the supported plan/acceptance contracts.

The entry point for D's CLI/harness is
`orchestrator.service.CollaborationService.run_goal(goal, config)`.
Use `orchestrator.bootstrap.build_service()` to assemble it with explicit adapters.
See [Section 2: routing and adapter design](docs/report/section-2.md) and the
system architecture document for composition, contract details and known limits.
The provider adapter targets DeepSeek only; HKGAI integration requires a separate
adapter.
