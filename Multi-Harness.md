# Multi-harness

TAUT's sources are harness-neutral; **harnesses are pluggable adapters** over
the same artifacts. One workspace can carry several toolchains side by side,
each through its harness's native mechanisms.

## What renders where (today's adapters)

| | claude-code | codex | opencode |
|---|---|---|---|
| Always-on instructions | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` (shared, rendered once for the pair) |
| Skills | `.claude/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` | `.agents/skills/` — **shared with codex** (reads the Agent Skills standard natively; one copy, one lock row) |
| Agents | `.claude/agents/<role>.md` | via its config surface | `.opencode/agents/<role>.md` |
| Config (model, permissions, hooks) | `.claude/settings.json` | `.codex/config.toml` | `opencode.json` (+ native strict skill allowlist) |
| MCP servers | `.mcp.json` | `.codex/config.toml` | `opencode.json` |
| Gate wiring | PreToolUse hooks + prompt sweep + session banner | PreToolUse + prompt sweep + session banner | `tool.execute.before` plugin (deny = thrown error); no prompt sweep — first tool call catches drift; best-effort banner |

The per-harness trees are **disjoint by construction** (the shared
`.agents/skills` tree is a deliberate exception: codex and opencode both read
the same Agent Skills standard, so it installs once) — enabling several never
collides. Toggle harnesses from the panel or `taut.mjs apply
--enable-harness/--disable-harness` without a re-setup; secrets, selections
and memory survive every switch.

## Model profiles ride along

The pack's model ladder pins model + reasoning effort per role, **per
harness**, enforced through each harness's own config surface
(`settings.json` model/effort — workspace settings beat user defaults;
`config.toml` model keys; `opencode.json` `model`). The gate advises when a live session deviates from
the pin.

## The design rules

- **Capability mapping, not lowest common denominator.** Each adapter maps the
  artifact model onto its harness's native mechanisms as fully as that harness
  allows; where a capability is weaker, the degradation is **recorded and
  surfaced** (lock, panel) — never hidden.
- **Enforcement strength may differ per adapter** and is honestly reported;
  see [[Security Model]].
- **The adapter set is open.** Supporting a new harness means adding its id to
  the registry (`lib/constants.mts`) plus its adapter seams — packs and
  workspaces never change shape. Adapter contributions are welcome:
  [CONTRIBUTING](https://github.com/yurgeno/taut/blob/master/CONTRIBUTING.md).
