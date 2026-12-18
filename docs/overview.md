# Project Overview

This document explains the current cross-module contract. Callable signatures are
defined in `protocol/models.py` and `protocol/ports.py`; the team schedule is in
[project-plan.md](project-plan.md). Course requirements remain authoritative even
when implementation is incomplete. Record gaps instead of silently relaxing them.
See [usage and integration](usage-and-integration.md) for current status and setup.

## 1. What we are building

A multi-agent collaboration platform. A user states a goal in natural language;
the system decomposes it into a task graph, dispatches tasks to agents with
different roles, executes and verifies the work, and produces deliverables.

It is not a single chatbot with a long prompt. It is an orchestration layer: one
planner, several workers with different tools, a deterministic verifier, plus per-agent memory
that persists across tasks.

Models are served through the DeepSeek or HKGAI API only. OpenAI and Anthropic
APIs are prohibited by the course specification.

## 2. Required capabilities

| # | Capability | How we satisfy it |
|---|---|---|
| 1 | One-to-one chat between a human and any agent; group chat with multiple agents and humans | Unified message bus; every agent is addressable |
| 2 | Autonomous delegation: decomposition, role negotiation, subtask dispatch, including worker-to-worker requests | Planner produces a task graph; a worker may request a subtask that the scheduler inserts |
| 3 | Human-in-the-loop: pause for clarification or approval before risky actions | Approver interface with two modes: interactive and policy-driven |
| 4 | Per-agent memory and evolution across tasks | Private memory file per agent; reflections written after a task and retrieved before similar tasks |
| 5 | Sandbox isolation: separate working directory and execution environment per agent | One short-lived container per Docker code execution call, mounting only the assigned workspace; file tools enforce workspace path checks |
| 6 | Tools: web search, file CRUD, code execution, git commit and push | Four tool families in `tools/`, executed in the Docker sandbox or on the host as configured |

The platform is implemented across the modules listed in section 6: planning and
Worker execution in `protocol/`, `orchestrator/` and `runtime/`; B's tools and
Docker sandbox; C's profiles and private memory; and D's message bus, CLI,
scenario runner and evaluation harness. The deterministic `Verifier.check()`
checks declared rules and returns defects to the scheduler for bounded retries;
the `critic` profile role is reserved and there is no separate conversational
Critic. Worker memory and managed-scenario memory are implemented; automatic
Planner memory remains out of scope. Git tools are verified against a local bare
repository; hosted Git acceptance is separate from automated evaluation.

## 3. Execution pipeline

```
User goal
  └→ Plan: Planner produces a task graph and accepts optional memory context
       └→ Dispatch: scheduler assigns tasks to agents in dependency order
            └→ Execute: each agent calls tools inside its own sandbox
                 ├ Missing capability → request a subtask → scheduler inserts a child node
                 │                    → verified as usual → result returned to requester
                 └→ Structured report (artifact paths · changes · self-assessment · blockers)
                      └→ Verify: the deterministic verifier checks acceptance criteria
                           ├ Fail → returned with a defect list, up to a retry limit
                           └ Pass → artifacts collected, available downstream
                                └→ Reflect: the Worker writes a private reflection when enabled
                                     └→ Feeds the next task
```

Free-form negotiation happens only during planning, with a round limit. Execution
follows a deterministic schedule. Without that boundary the system becomes slow,
expensive and impossible to reproduce.

## 4. Core contract: the task graph

Every module reads and writes this shape. It is defined in `protocol/` as a
pydantic model and must not be redefined elsewhere.

```json
{
  "task_id": "t3",
  "title": "Collect competitor pricing",
  "assignee": "researcher",
  "parent_task": null,
  "depth": 0,
  "depends_on": ["t1"],
  "inputs": [
    {"from_task": "t1", "path": "brief.md", "as": "inputs/brief.md"}
  ],
  "acceptance": [
    {"type": "file_exists", "path": "outputs/competitor_pricing.md"},
    {"type": "text_contains", "path": "outputs/competitor_pricing.md", "text": "Sources"}
  ],
  "outputs": ["outputs/competitor_pricing.md"],
  "max_retries": 2
}
```

Rules:

- `acceptance` must be machine-checkable. "High quality" cannot be counted.
- The Role A implementation uses typed `AcceptanceRule` objects, not free-text
  assertions. The initial vocabulary is `file_exists`, `text_contains` and
  `pytest_passes`; D owns their actual interpretation and implementation. A file
  existence check alone does not establish content quality. New criteria require
  agreement with D and an evaluator implementation.
- Shared `PlanPreflight` defaults to D's implemented `file_exists` and
  `text_contains` rules. The application declares other implemented rules through
  `build_service(supported_acceptance_types=...)`; declaring support does not
  implement `pytest_passes`. Input and goal file paths must match published
  declarations before execution. See the [integration guide](usage-and-integration.md#33-plan-preflight).
- `inputs` never contains an absolute path or another agent's workspace path.
- `depth` is 0 for planner-created tasks and 1 for worker-requested subtasks.
  Deeper nesting is not supported.
- A worker never calls another agent directly. It requests a subtask and the
  scheduler inserts it, so the new node still goes through verification and still
  counts towards the metrics.

## 5. Artifact handoff

Isolation and dependency pull in opposite directions: agents must not read each
other's workspace, but downstream tasks need upstream output.

| Directory | Owner | Access |
|---|---|---|
| `workspaces/<agent>/` | that agent | only its own container, read and write |
| `workspaces/<agent>/memory/` | that agent | private memory, survives task cleanup and container rebuild |
| `artifacts/<run_id>/<task_id>/` | orchestrator | written by the host process, invisible to agents |

Subdirectories inside a workspace do not share the same lifetime:

| Subdirectory | Lifetime |
|---|---|
| `inputs/` | rebuilt for every task attempt |
| `outputs/` | rebuilt for every task attempt; copied to `artifacts/<run_id>/<task_id>/` after acceptance |
| `memory/` | persists across tasks and across container rebuilds |

Memory lives inside the workspace rather than in a central directory so that
isolation is verifiable from the filesystem, not merely asserted by code: agent A
cannot read agent B's memory because A's container never mounts it.

1. Before a task starts, the orchestrator copies the artifacts named in `inputs`
   from `artifacts/<run_id>/<from_task>/` into `workspaces/<assignee>/inputs/`.
2. The worker reads only its own `inputs/` and writes to `outputs/`.
3. After the verifier accepts the task, the orchestrator copies `outputs/` into
   `artifacts/<run_id>/<task_id>/`, making it available downstream.
4. A failed task never reaches `artifacts/`, so downstream work cannot consume
   unverified output.

The implementation namespaces archives by run:
`artifacts/<run_id>/<task_id>/`. References in `inputs` remain task-relative,
so an output `outputs/brief.md` is referenced as `path: brief.md`. Task acceptance
paths are workspace-relative; `TaskGraph.goal_acceptance` paths are relative to
the final task's archive. `memory/` is not removed between runs. Suspended parent
inputs/outputs are saved under `.agentverse-state/<run_id>/` and restored before
resumption, including when the child uses the same agent. Runs sharing a workspace
root are serialized by an exclusive lease.

## 6. Module map

| Directory | Owner | Responsibility |
|---|---|---|
| `protocol/` | A | Data models and schema |
| `orchestrator/` | A | Planning, scheduling, HITL gate |
| `runtime/` | A | Agent main loop |
| `profiles/` | C | Per-agent prompts and tool allowlists |
| `tools/` | B | Four tool families |
| `sandbox/` | B | Container and directory isolation |
| `memory/` | C | Memory storage and retrieval |
| `harness/` | D | Evaluation harness |
| `ui/` | D | CLI |
| `bus/` | D | Message bus and trace |
| `docker/` | B | Container image and compose |
| `docs/` | shared | Layout per `docs/README.md`; D merges the report but does not rewrite other members' chapters |

## 7. Out of scope

- Parsing or generating PDF, DOCX or PPTX. Document deliverables are Markdown and
  plain text only. Code, configuration and data files are unaffected.
- A polished front end. A CLI is sufficient; the grade depends on the backend.
- Vector databases. Memory holds a few hundred entries; keyword and character
  similarity is enough.

## 8. Environment

Six variables, defined in `.env.example`:

The current client supports DeepSeek only. HKGAI needs a separate adapter;
copying `.env.example` does not load environment variables.

| Variable | Purpose | If missing |
|---|---|---|
| `LLM_BASE_URL` | DeepSeek or HKGAI endpoint | startup fails |
| `LLM_API_KEY` | model key | startup fails |
| `LLM_MODEL` | model name | startup fails |
| `SEARCH_API_KEY` | search API | Web search fails explicitly. A keyless fallback is not implemented; silent degradation would make evaluation results incomparable across environments. |
| `GITHUB_TOKEN` | push to the sandbox repository | git tool reports unavailable |
| `GITHUB_SANDBOX_REPO` | dedicated sandbox repository | same as above |

The Docker code executor uses a fresh container per call. Its assigned
workspace mount persists across calls. File tools, web search and Git run
on the host; file tools enforce path checks. See [the Docker backend guide](../docker/README.md)
for container limits and the explicit host fallback.

## 9. Metrics

Two completion figures are reported, because the course specification mentions
sub-tasks and overarching goals:

- `goal_completion_rate`: goals passed / total goals, where a goal passes when its
  final artifact exists and that artifact meets its acceptance criteria (contract 10)
- `subtask_completion_rate`: passed nodes / all nodes in the task graph, including
  worker-requested subtasks

For the integration baseline, execution time is
`(RunResult.finished_at - RunResult.started_at).total_seconds()` from `run_goal()`;
it includes planning, waiting, execution, final verification and reflection work
completed before return. Do not start timing at the first Worker. D should also
retain stage timestamps if an official harness specifies another endpoint. All
three aggregates belong to `harness/` (contract 2); its current CLI runs the fixed
`offline-smoke --mock` suite. Failed planning still contributes to the goal denominator.

## 10. Cross-module contracts

These are the integration baseline used across the repository. The listed owner or
owners maintain each contract; callers reuse it rather than reimplement it.
Contract changes require a reviewed PR, synchronized documentation and a changelog
entry.

| # | Contract | Owner | Rule |
|---|---|---|---|
| 1 | Verdict logic (`file_exists`, `text_contains`, `pytest_passes`) | D | `harness/verdict.py` implements file/text checks and opt-in pytest checks via B's runner. Trusted host fixtures are supported; generated code needs container isolation. A receives the configured capability set explicitly. |
| 2 | Metric computation | D | Only `harness/` computes `goal_completion_rate`, `subtask_completion_rate` and duration. Other modules expose raw facts, never aggregates. |
| 3 | Event schema | D | `bus/trace.py` maps A's Observer callbacks and wraps B's tools into JSONL records. Full chat routing remains separate work. |
| 4 | `ToolResult` | A | One pydantic model in `protocol/`, fields `ok` `data` `error` `elapsed` `meta`. Tools return this model instead of defining their own envelope. |
| 5 | Memory location and workspace lifecycle | B, C | Memory at `workspaces/<agent>/memory/<agent_id>.jsonl`. `inputs/` and `outputs/` are rebuilt per task; `memory/` survives cleanup and container rebuild. |
| 6 | `AgentProfile` | A model, C data | A defines the model in `protocol/`; C fills `profiles/*.yaml`. The runtime loads declared fields only. |
| 7 | Failure vocabulary | A | Enum in `protocol/`. C tags reflections with it and D aggregates by it. No module invents new strings. |
| 8 | Retry levels | A task, B tool | Task-level `max_retries` lives in the task graph; tool-level `tool_retries` lives in tool config. Metrics count task-level retries only. |
| 9 | `memory_enabled` | D, A, C | The harness passes it in `RunConfig`; false disables historical memory retrieval/injection while task execution continues. `write_memory` independently controls post-task reflection writes. D/C must fix both flags and initial memory snapshots in experiments. |
| 10 | Goal verdict | D | `goal_passed` means the final artifact exists and its acceptance passes. It does not require every node to pass. |
| 11 | `docs/` layout | shared | Write access is shared; layout and naming are defined in `docs/README.md`. |
| 12 | HITL decision record | A | A writes the decision and assumptions into the task result; D's trace is a copy. On conflict, the task result wins. |
| 13 | Memory facade | C implements, A calls | Async `retrieve(agent_id, task) -> str` and `reflect(task, result) -> None`; `result.critique` may be absent. Record-level helpers stay internal to C. |
| 14 | Application assembly | A helper, D application | `orchestrator.bootstrap.build_service()` receives real adapters; D owns environment loading, container lifecycle coordination, trace flush and client shutdown. |
| 15 | Progress and change records | shared | Progress goes in PRs/tracking issues; contract/document changes go in `docs/changelog.md`. No `docs/weekly/` directory. |

Contract 10 is why two completion figures are reported: a goal can be delivered
while a non-critical node failed, and the subtask figure keeps that visible instead
of hiding it.

## 11. Implementation and integration status

The shared models are defined in `protocol/models.py`, adapter interfaces in
`protocol/ports.py`, and a validated example in `protocol/example_graph.json`.
Full implementation and integration notes are in
[docs/report/section-2.md](report/section-2.md),
[section-3.md](report/section-3.md),
[section-4.md](report/section-4.md) and
[section-5.md](report/section-5.md); the consolidated system description is
[docs/architecture.md](architecture.md).

The CLI, scenario runner and evaluation harness use these contracts. `Observer`
contains typed callbacks which D maps to its event schema; D owns the verifier,
trace store and harness. Offline tests exercise the implementation with
explicitly scripted models and test doubles; they do not constitute dev, mid or
final evaluation results or container-isolation proof.

For formal evaluation, D supplies the dataset's fixed goal acceptance rules via
`CollaborationService.run_goal(..., goal_acceptance=rules)`. The Planner preserves
these rules rather than replacing them with model-proposed criteria.
