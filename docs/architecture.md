# AgentVerse System Architecture

This document is the consolidated system architecture description for the
AgentVerse multi-agent collaboration platform at the final submission state:
code committed at `c9706e4` and merged into `main` and `develop` with
documentation-only commits on top of it. It covers the
areas singled out by the course specification: multi-agent routing and
collaboration, memory and evolution, and sandboxed execution. It also records
the tools, interfaces, evaluation harness and known limits needed to read the
implementation and its evidence.

Detailed design notes remain in the chapter documents under `docs/report/`:

- [Routing and collaboration logic](report/section-2.md)
- [Sandbox implementation and threat model](report/section-3.md)
- [Private memory and evolution](report/section-4.md)
- [Evaluation harness and file workflow](report/section-5.md)
- [Cross-module contracts and code map](overview.md)
- [Usage and integration guide](usage-and-integration.md)

## 1. System overview

AgentVerse turns a natural-language request into verified files. In the general
pipeline, a Planner decomposes the goal into a task graph, the Scheduler
dispatches ready tasks in dependency order, role-specific Workers execute tools
inside isolated workspaces, and a deterministic verifier checks each task's
acceptance criteria. A task that fails verification returns to the responsible
Worker with a defect list until it passes or reaches its retry limit. Accepted
files become the inputs of later tasks, and each Worker writes a private
reflection that can be retrieved on later tasks.

The repository also implements a second route for instructor-provided scenario
packages (the Mid Test and Final Test). The CLI loads the four role prompts into
one group, the roles take turns discussing and producing work, and a managed
runner assigns each required artifact to its owner, sends defects back for
bounded repair, and records operator acceptance. The generic managed path used
for single-task packages such as the Final Test shares the same discussion and
repair machinery without the task-specific verifiers of the three Mid-test
scenarios.

| Component | Owner | Code |
| --- | --- | --- |
| Shared models, acceptance rules, tool/result contracts | A | `protocol/` |
| Planning, scheduling, HITL approvals, artifact handoff | A | `orchestrator/` |
| Agent loop, model client, discussion policy and handoffs | A | `runtime/` |
| File, code, search and Git tools; Docker sandbox | B | `tools/`, `sandbox/`, `docker/` |
| Worker memory and role profiles | C | `memory/`, `profiles/` |
| Message bus, traces, CLI, scenario runner and evaluation harness | D | `bus/`, `ui/`, `harness/` |

## 2. Communication and collaboration

### 2.1 Message bus and conversations

`bus/messages.py` stores conversations, fixed membership and ordered message
events (including assignment, negotiation, delegation and handoff events) in
SQLite. It exposes private one-to-one conversations between a human and any
agent as well as group conversations with several agents and the instructor.
History queries check membership. The CLI exposes `messages create`,
`messages publish` and `messages history`; `ui/chat.py` and `ui/group_run.py`
drive directed Worker chats and group goal runs, and `ui/clarification.py`
handles terminal clarification prompts.

Scheduler and tool events are written as JSONL traces by `bus/trace.py` and can
be replayed with `ui/replay.py`. Traces carry identifiers and metadata; they do
not contain prompts, credentials or file contents.

### 2.2 Task graph, planning and scheduling

The shared contract is the `TaskGraph` in `protocol/models.py`. Each task has a
stable identifier, assignee, dependency list, declared inputs, machine-checkable
acceptance rules, declared outputs and a retry limit. `orchestrator/planner.py`
produces and validates the graph, may invite specialist bids, and reserves calls
for a final negotiation and repair cycle. `orchestrator/preflight.py` checks
paths, dependencies and verifier capabilities before a graph is accepted.

`orchestrator/scheduler.py` runs ready tasks serially in dependency order. A
task moves through pending, running, reviewing, waiting states, success or
failure; dependency failure blocks downstream tasks. `orchestrator/artifacts.py`
publishes accepted outputs and snapshots a suspended parent's workspace when it
waits for a delegated child.

### 2.3 Autonomous delegation

A Worker never calls another agent directly. When it lacks a capability, it
returns a delegation request; the Scheduler validates the requested child,
inserts it into the graph and resumes the parent when the child finishes. The
implemented limit is one delegation level and at most two child tasks per node.
Delegated children go through the same acceptance checks and count in the
subtask metrics. Child outputs are copied under the parent's `inputs/delegated/`
directory after restoration.

### 2.4 Human-in-the-loop

`orchestrator/approvals.py` provides interactive and policy-driven approvers.
Tools marked `requires_approval` pause the agent before execution and resume the
same call only after an approved decision; currently `file_delete` and
`git_push` require approval. In the scenario runner, clarification messages pause
for a human reply when a reply timeout is configured. In automatic mode
(`--hitl-pause-sec 0`) a `[HITL]` marker is counted but no human reply is posted.
Every decision is recorded in the task result and copied to the trace.

### 2.5 Instructor scenario routing

`harness/scenario.py` loads one scenario folder containing role prompts and two
ordered task files. `ui/scenario.py` initializes a session, runs Task 1 and
Task 2 in the same conversation, accepts complete candidate sets with hash
checking and exports a scoring bundle. In managed mode the workflow gives one
initial round and up to three rework rounds by default, sends each defect to the
artifact owner, and keeps per-task summaries, snapshots and metrics. The three
course scenarios use task-specific verifiers in `harness/scenario_software.py`,
`harness/scenario_newsroom*.py` and `harness/scenario_fund_sources.py`; unknown
scenario packages and single-task packages run through the generic managed path
in `ui/scenario_delivery.py`, which uses a declared output file (defaulting to
`outputs/task-N.md`) and checks non-empty UTF-8 files, basic Python/JSON syntax
and optional web-search evidence when the task asks for it.

## 3. Memory and evolution

Evolution means cross-task memory, not model training. Each Worker owns one
private JSONL file at `workspaces/<agent_id>/memory/<agent_id>.jsonl`. The
`memory/jsonl_memory.py` implementation validates each record and isolates
reads and writes by agent identifier; malformed or mismatched records are
skipped. A reflection is written by a deterministic template from the terminal
`TaskResult` when `write_memory` is enabled; no extra model call is used.

Before a task, the runtime calls `retrieve(agent_id, task)` when `memory_enabled`
is true. Retrieval ranks earlier records by token overlap (lowercase ASCII
words of at least two characters plus overlapping two-character tokens for
contiguous CJK runs), prefers recent records on ties, returns at most three
records and bounds the injected context. The repository also implements
scenario-level memory in `memory/scenario_memory.py`: after a managed task the
runner derives short lessons from tool use and defects for each role, and the
next task retrieves matching lessons. Retrieval and writing can be disabled
independently for controlled comparisons.

`harness/memory_recall.py` provides the M2 bilingual recall probe (top-one
marker recall on three paired English and Chinese topics). The M3 comparison
protocol is documented in `docs/report/section-4.md` and requires identical
task suites, prompts, tool permissions, limits and starting memory snapshots;
retrieval hit rate alone is not evidence of performance improvement. Known
limits: Planner memory and a separate Critic-agent memory lifecycle are not
implemented, retrieval is lexical rather than semantic, and JSONL histories
have a documented compaction policy but no automatic compaction.

## 4. Sandbox and workspace isolation

### 4.1 Workspace derivation and path checks

Each tool call receives a workspace derived by `SandboxToolExecutor` from the
application root and the caller's `agent_id`: `root/workspaces/<agent_id>`. No
tool accepts a workspace or root argument. Every filesystem path passes through
`sandbox/paths.py:resolve_within`, which resolves `..` and symlinks before
checking that the target is the root or inside it. Violations return a structured
`ToolResult` error instead of raising.

Workspace directory lifetimes keep tasks isolated while allowing handoffs:

| Path | Lifetime |
| --- | --- |
| `workspaces/<agent_id>/inputs/` | rebuilt for each task attempt from declared upstream outputs |
| `workspaces/<agent_id>/outputs/` | rebuilt for each attempt; copied to the archive only after acceptance |
| `workspaces/<agent_id>/memory/<agent_id>.jsonl` | persists across tasks and container rebuilds |
| `artifacts/<run_id>/<task_id>/` | host-owned archive of accepted outputs only |
| `.agentverse-state/<run_id>/<task_id>/` | snapshot used while a parent waits for a delegated child |

### 4.2 Code execution

`tools/code_exec.py` runs Python in a fresh Docker container per call by default
(the `docker` backend), mounting only the caller's workspace. The container
disables networking, uses a read-only root with a small writable `/tmp`, drops
capabilities and new privileges, and limits CPU, memory and process count; the
default execution timeout is 10 seconds with a 30-second ceiling. The explicit
`CODE_EXEC_BACKEND=subprocess` fallback exists for CI without a Docker daemon
and provides no container isolation. `docker/README.md` lists the exact flags
and build command.

### 4.3 Git tools and verifier test runner

`tools/git.py` creates a repository inside the workspace and refuses to operate
outside it; it verifies that the repository top level is the workspace, disables
hooks and user/system config for every call, rebuilds the subprocess environment
from an allowlist and injects the push token only into the call URL. `git_push`
and `file_delete` require approval. `sandbox/test_runner.py` implements
`pytest_passes` on the verifier side and is deliberately not exposed as an agent
tool.

The threat model and remaining risks are detailed in
[docs/report/section-3.md](report/section-3.md): path and symlink escapes,
cross-agent access, project-repository commits and hook execution are blocked;
credential leakage through generated output remains open; prompt injection is
bounded by workspace confinement and approval gates rather than content
filtering.

## 5. Tool and action space

`tools/registry.py` binds nine tool definitions to handlers. The runtime exposes
only tools listed in the role's `AgentProfile` (`profiles/` and
`profiles/scenarios/*.yaml`).

| Tool | Purpose | Approval |
| --- | --- | --- |
| `file_read` | Read a UTF-8 file with a size cap | — |
| `file_write` | Create or overwrite a UTF-8 file; syntax-checks Python/JSON | — |
| `file_patch` | Replace one exact, uniquely occurring text block | — |
| `file_list` | List a workspace directory | — |
| `file_delete` | Delete one file inside the workspace | required |
| `code_exec` | Execute Python in the Docker sandbox (or explicit subprocess fallback) | — |
| `web_search` | Search the web through Tavily | — |
| `git_commit` | Commit files inside the workspace repository | — |
| `git_push` | Push to the configured sandbox repository | required |

Tools return plain JSON-serialisable data through `ToolResult`; `code_exec`
reports a program's non-zero exit code as data, not as a tool failure. Search
requires `SEARCH_API_KEY`. Human-readable deliverables are Markdown or plain
text; parsing and generation of PDF, DOCX and PPTX documents are out of scope.

## 6. Models, profiles and user interface

All model calls go through `runtime/client.py`, which implements the DeepSeek
chat-completions adapter and performs no provider fallback. `LLM_BASE_URL`,
`LLM_API_KEY` and `LLM_MODEL` configure it; `LLM_THINKING` defaults to
`disabled`. The HKGAI adapter is not implemented. `.env` files are not loaded
automatically by the client; applications must export variables or load them
before start-up. Role prompts and tool allowlists are YAML `AgentProfile` files
in `profiles/` and `profiles/scenarios/`.

The user interface is a CLI (`ui/cli.py`) supporting natural-language goals,
group creation, direct Worker chat, group goal runs and clarification replies,
plus the Mid/Final scenario workflow (`mid-test init/run/say/accept/export`) and
trace replay. A minimal Streamlit/Gradio front end is not included; the CLI is
the supported interface.

## 7. Evaluation harness and metrics

`harness/metrics.py` defines goal-level and subtask-level completion and a run
summary; it is the only module that computes aggregate rates, and it keeps
failed and blocked nodes in the denominator. `harness/reporting.py` writes
UTF-8 JSON reports and refuses to overwrite existing files. `harness/run.py`
runs fixed suites such as the offline six-case smoke suite (`--mock`), while
`harness/t1.py`, `harness/t2.py`, `harness/memory_recall.py` and the scenario
modules provide focused checks. `bus/trace.py` records per-run JSONL traces with
sequence numbers and UTC timestamps; `ui/scenario_metrics.py` records per-task
duration, model calls, tokens, rework rounds, memory recalls/writes and HITL
triggers for managed scenario sessions in `metrics.json` and `metrics.md`.

The course evaluation uses the released Mid-test (three scenarios, two tasks
each) and Final Test (Task Package 4) packages through the managed CLI. Runs
record the code snapshot, configuration, attempt IDs, candidate hashes and
acceptance decisions so results can be reproduced and audited.

## 8. Requirement coverage summary

| Specification area | Implementation |
| --- | --- |
| 2.1 Communication and collaboration topologies | SQLite message bus with private/group conversations; Planner/Scheduler delegation; interactive and policy HITL gates |
| 2.2 Memory, evolution and workspace isolation | Per-agent private JSONL memory with reflection/retrieval; derived workspaces and artifact handoff; Docker sandbox and path containment |
| 2.3 Action space | Five file tools, Python execution, Tavily search, Git commit and push |
| 2.4 File formats | Markdown and plain-text deliverables; no PDF/DOCX/PPTX generation |
| 2.5 User interface | CLI with goal, group chat, clarification and scenario commands |
| 2.6 LLM backbone | DeepSeek adapter only; no OpenAI/Anthropic usage |
| Evaluation metrics | Goal/subtask completion, duration, tokens, model calls, rework and HITL counters in harness and scenario metrics |

## 9. Known limits and out of scope

- A separate conversational Critic Agent and automatic Planner memory are not
  implemented; verification is deterministic and Planner memory is externally
  supplied.
- The optional `subprocess` code execution backend has no container isolation;
  Docker is required for the reported software and fund scenario results.
- Git push is tested against a local bare repository; hosted Git acceptance is
  separate from the automated evaluation.
- The Docker sandbox provides process, filesystem and network containment but
  not crash recovery or concurrent runs on the same workspace root.
- Memory retrieval is lexical token overlap (ASCII words and CJK bigrams), not
  semantic search; history compaction is documented but not automatic.
- The HKGAI provider has no adapter; `.env` loading belongs to the caller or
  launcher, not the client.
