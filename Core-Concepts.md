# Core concepts

Short definitions, linked to the canonical reference. Reading order roughly
matches how the pieces meet you in practice.

### Harness
The agent runtime you sit in — it runs the loop, owns permissions, config and
hooks. TAUT is **harness-agnostic**: sources are authored once, harness-neutral,
and compiled per harness through **adapters** (currently `claude-code`,
`codex` and `opencode`; the set is designed to grow). See [[Multi-Harness]].

### Engine
This repository: the compiler, the lock, the gate, the panel. It ships **no
content** and hardcodes nothing about any project.

### Data pack
A git repository holding everything project-specific as reviewable files. Six
element kinds: **skills** (`skills/<name>/SKILL.md`, self-describing wiring in
frontmatter `metadata.taut`), **agents** (installed only when a selected skill
names them), **MCP servers** (`catalog/mcp.json` — package pins + env variable
NAMES), **runbooks**, **flow documents** (`docs/FLOW-*.md` — a documented launch
order over installed skills), and the **repo map** (per-artifact repo bindings,
linted at compile). Plus per-project **deployment configs**
(`<project>/deployment.json`) and `docs/LAWS.md`, which every workspace ships
as a core document. Reference: [PACK.md](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).

### Workspace
The compiled folder you open with your harness — a **build artifact**: delete
and recompile at will. Nobody edits it by hand; behavior changes happen in the
pack. [HANDBOOK §3](https://github.com/yurgeno/taut/blob/master/docs/HANDBOOK.md)
maps its anatomy.

### taut.lock
Written at compile time: the **engine commit**, the **pack commit**, and a
sha256 for every installed file. "Which toolchain did that session run?"
has a one-line answer.

### The gate
A self-contained script wired into the harness's hooks. A managed skill or
agent whose file drifted from the lock is **blocked at invocation**
(fail-closed); core drift flags every prompt; managed invocations are logged
to instance telemetry. [HANDBOOK §4](https://github.com/yurgeno/taut/blob/master/docs/HANDBOOK.md).

### Modes
`strict` — only the compiled toolchain runs: foreign skills,
workspace-file-backed agents and unlisted MCP servers are denied at invocation
(harness built-ins stay untouched). `normal` — the managed set is still
guarded, but private additions are allowed. Toggle from the panel or
`taut.mjs apply --mode …`.

### Actualization verbs
`status` (how far engine & pack moved past your pins) · `update` (re-pin,
deliberately; `--data-only` for pack-only) · `repair` (restore the recorded
state) · `verify` (artifact hashes vs the lock) · `check` (readiness:
integrity, live gate probe, repos, MCP handshakes) · `apply` (batched toggles:
skills, MCP, repos, harnesses, mode). Inside a workspace, `node ui <verb>`
runs any of them scoped there; bare `node ui` opens the panel.

### Memory
Instance data (ticket artifacts, telemetry) lives in a **sibling folder**
(`<workspace>-memory`), symlinked into the workspace. Recompiles and deletions
never touch it.

### Capability markers
Conditional compilation for prose: `<!-- atlas:on -->` … blocks are kept or
dropped per workspace, so no workspace carries directives — or tool
allowlists — for capabilities it does not have.
[PACK.md §3](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).

### Model profiles
The pack declares a model ladder (per-harness model, reasoning effort,
use-when) plus the tier the orchestrator session runs on; the compiler enforces
it through each harness's own config surface, and the gate advises when a live
session deviates. [PACK.md §8](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).
