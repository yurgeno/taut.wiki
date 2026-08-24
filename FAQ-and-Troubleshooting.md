# FAQ & troubleshooting

[HANDBOOK §11](https://github.com/yurgeno/taut/blob/master/docs/HANDBOOK.md)
is the canonical troubleshooting section; this page collects the questions
people actually ask.

### Setup fails with a Node version error
TAUT needs **Node ≥ 24**: the compiler is TypeScript executed natively via
type stripping. Compiled workspaces themselves run on any Node.

### Setup finds no member repositories
Repos are scanned from the **workspace folder's parent** — the workspace must
sit next to the repositories it will work with, and at least one must be
selected. `mkdir + git init` a stub if you are just trying the example pack.

### `status` says BEHIND — what now?
Nothing is wrong: the engine and/or the pack moved past your pins. Read the
listed changes, then `node ui update` to re-pin (or `update --data-only` for
the pack alone). Nothing updates by accident.

### A skill or agent is BLOCKED at invocation
Its file drifted from `taut.lock` — someone edited the workspace copy
directly. `node ui repair` restores the recorded state. If the change was
*meant*: make it in the pack, pass its validation, merge, then `update`.

### update vs repair vs verify?
`verify` only *reports* hash mismatches. `repair` *restores* the pinned state
without changing pins. `update` *moves* the pins to current engine/pack and
recompiles. Rule of thumb: unexpected drift → repair; deliberate upgrade →
update.

### Where does TAUT look for my pack?
`--data` → the workspace's `.taut/local.json` binding → `TAUT_DATA` env →
`<workspace-parent>/taut-data` (the sibling convention) → `~/taut-data`.
Nothing found → setup fails with the fix: clone
[taut-data-community](https://github.com/yurgeno/taut-data-community) to
`~/taut-data`. The choice is recorded and pinned; see
[[Command Cheat Sheet]].

### MCP servers can't see my tokens
Fill `<workspace>/.taut/local.env` (names are prefilled). No `export` needed —
the launcher reads the file itself at server start. After filling, restart the
harness or reconnect MCP.

### Codex doesn't load the toolchain on first open
TRUST the project when Codex asks — that loads `.codex/config.toml` (MCP,
hooks) and the project artifacts.

### Can I delete the workspace?
Yes — it is a build artifact. Ticket memory and telemetry live in the sibling
`<workspace>-memory` folder and survive; recompile with `setup` any time.

### The panel refuses an action
The panel is loopback-only and mutating actions are token-guarded — use the
URL it printed at start (it carries the token), not a hand-typed one.

### Sessions talk to me in the wrong language
The session language is deployment policy, not a harness setting:
`defaults.languages.chat` in the deployment descriptor. A fixed code means the
session always uses it; `"auto"` means the session mirrors the language you
write in chat (pasted tickets/logs/code never switch it); an
`{options, default}` choice is asked once at setup and changed later with
`node ui apply --chat-language <code>`. With a fixed value or `auto` there is
nothing to override in the workspace — change the pack. Reference:
[PACK.md §6](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).

### Which platforms are supported?
**Linux and macOS only** — the framework is developed and tested on these two
platforms. Windows is not supported.

### Is my pack content sent anywhere?
No. The engine is fully local: it reads your pack, writes your workspace, and
talks to nothing else. It has zero runtime dependencies.
